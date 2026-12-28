**English** | [Česky](README.cs.md)

# Self-healing services: Uptime Kuma → n8n → Proxmox → Discord

A small automation that tries to **safely** fix a crashed service running in an LXC container and, if that does not help, calls a human and offers a restore from backup. It is not "restart everything that fails", but a tightly limited intervention with safeguards.

## How it works

1. **Uptime Kuma** monitors the service and sends a webhook to n8n when it goes DOWN.
2. **n8n** checks the token in the header and decides whether it is allowed to act.
3. If allowed, it performs a single reboot of the container through the **Proxmox API**.
4. Services with `precheck` are tested before the reboot; if they already respond, nothing is restarted. Otherwise it waits, verifies the service again (healthcheck) and posts the result to **Discord**.
5. Anything unexpected = a **critical alert for a human**; the automation does nothing more.

```
Kuma (DOWN) → webhook → n8n
   → is it DOWN? → whitelist + cooldown → CT state in Proxmox
   → reboot CT → wait → healthcheck
        ├─ OK     → Discord: info "service is running again"
        └─ failed → Discord: CRITICAL, a human steps in
```

## Safeguards (the most important part)

| Rule | Why |
|---|---|
| **Whitelist** of monitors the automation may touch | nothing unknown gets restarted |
| **Reboot only**, and only of a running, unlocked container | self-healing never starts a stopped CT, deletes anything or restores a backup |
| **Cooldown** (default 1 attempt per 60 min per service) | no restart loops |
| **One attempt**, no retries | if it did not help, the problem is elsewhere |
| **Tag `udrzba`** (maintenance) on the container | automation stays out while you work on the server |
| **Minimal API token rights** (only `VM.Audit` + `VM.PowerMgmt` on selected containers) | the self-healing token cannot restore a backup |
| Every error (API, healthcheck, locked, not whitelisted) | leads to a critical alert, never to another action |
| **No blind restore** | restoring data is always a human decision |

## Restore from backup (only after confirmation)

If the reboot and the following healthcheck fail, a second workflow (`restore-workflow.json`) is started:

1. It finds the latest backup of the container on the NAS.
2. It posts a Discord message with a link to a form, valid for 24 h.
3. After you type the container number, it backs up the current state, stops the container, restores it with the same IP, starts it and runs the healthcheck.
4. If a step fails, it reports to Discord and tries to start the container again.

Safeguards: only containers listed in `ALLOWED` (node "Pick backup"), a separate API token, nothing happens without confirmation. **Changes made since the last backup are lost.** The form has no login of its own: keep n8n reachable from your home network or VPN only, and keep the Discord channel private.

Restore token rights: a role with `VM.Audit`, `VM.PowerMgmt`, `VM.Backup` on the selected containers, `PVEDatastoreUser` on the backup and container storages, and `PVESDNUser` on the container's network (without it the restore fails with 403 after the container is already stopped).

**Test status:** the restore workflow passed a full run on a test container. Starting it from the self-healing workflow and its failure branch have not been tested yet.

## Requirements

- Uptime Kuma (Webhook notification with a custom header carrying a secret token)
- n8n (workflow in `workflow.json`)
- Proxmox VE with a user and an API token with a restricted role
- Discord, two webhooks (info and critical)

## Setup (short)

1. **Proxmox:** create a role with `VM.Audit` and `VM.PowerMgmt`, a user and an API token. If the token has privilege separation (privsep) enabled, add the ACL for **both the user and the token**, and only on the selected containers.
2. **n8n:** import `workflow.json`. Create the credentials:
   - Header Auth for the webhook (header with the secret token from Kuma),
   - Header Auth for Proxmox (`Authorization: PVEAPIToken=user!token=secret`),
   - two Discord webhooks (info, critical).
3. **Workflow:** in the "Whitelist + cooldown" node fill in `TARGETS`: Kuma monitor ID → container ID, name and healthcheck URL. Adjust the Proxmox address and node name in the URLs.
4. **Kuma:** add a Webhook notification (n8n URL, JSON body, header with the token) and enable it on the chosen monitors.
5. **Test on a throwaway container** (e.g. nginx), not on a production service.

## Maintenance

- The **tag `udrzba`** on a container in Proxmox switches the automation off for that container.
- Alternatively use Kuma's maintenance mode, or deactivate the workflow for a while.

## Recommended test

1. A test container with a simple service and its own Kuma monitor.
2. Stop the service → expect one reboot, healthcheck OK, a message on Discord.
3. Break the service permanently (e.g. mask the unit) → expect a reboot and a **critical alert**, no further attempt.
4. Repeat the outage within an hour → expect an alert (cooldown), no restart.
5. Set the tag `udrzba` → expect an alert, no restart.

## Lessons learned

- An API token with privilege separation needs an ACL on the user as well, otherwise Proxmox returns "Permission check failed".
- In n8n Header Auth, *Name* must be `Authorization` and *Value* the whole token string. Swapped fields give an invalid header error.
- The cooldown is consumed even by a failed attempt; lower it temporarily while debugging.
- The healthcheck must go the same way users reach the service, otherwise you are monitoring something else.

## Files

- `workflow.json`: self-healing workflow without credentials. Replace the placeholders `PROXMOX_HOST`, `PVE_NODE`, `MONITOR_ID_1`, `CT_ADDRESS`, `RESTORE_WORKFLOW_ID` and `ERROR_WORKFLOW_ID` with your own values.
- `restore-workflow.json`: restore from backup. Also replace `BACKUP_STORAGE` and `N8N_HOST`.
- `error-workflow.json`: Discord alert when a workflow itself fails.

## Security

The repository contains no passwords, tokens or webhook URLs. Secrets belong only in n8n's credential store.
