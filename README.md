**English** | [Česky](README.cs.md)

# Self-healing services: Uptime Kuma → n8n → Proxmox → Discord

A small automation that tries to **safely** fix a crashed service running in an LXC container and, if that does not help, calls a human. It is not "restart everything that fails", but a tightly limited intervention with safeguards.

## How it works

1. **Uptime Kuma** monitors the service and sends a webhook to n8n when it goes DOWN.
2. **n8n** checks the token in the header and decides whether it is allowed to act.
3. If allowed, it performs a single reboot of the container through the **Proxmox API**.
4. It waits, verifies the service again (healthcheck) and posts the result to **Discord**.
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
| **Reboot only**, and only of a running, unlocked container | never starts a stopped CT, deletes anything or restores a backup |
| **Cooldown** (default 1 attempt per 60 min per service) | no restart loops |
| **One attempt**, no retries | if it did not help, the problem is elsewhere |
| **Tag `udrzba`** (maintenance) on the container | automation stays out while you work on the server |
| **Minimal API token rights** (only `VM.Audit` + `VM.PowerMgmt` on selected containers) | restoring from backup is technically impossible |
| Every error (API, healthcheck, locked, not whitelisted) | leads to a critical alert, never to another action |
| **No blind restore** | restoring data is always a human decision |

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

- `workflow.json`: n8n workflow without credentials. Replace the placeholders `PROXMOX_HOST`, `PVE_NODE`, `MONITOR_ID_1` and `CT_ADDRESS` with your own values.

## Security

The repository contains no passwords, tokens or webhook URLs. Secrets belong only in n8n's credential store.
