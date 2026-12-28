[English](README.md) | **Česky**

# Samoléčba služeb: Uptime Kuma → n8n → Proxmox → Discord

Malý automat, který se pokusí **bezpečně** opravit spadlou službu v LXC kontejneru a, když to nepomůže, zavolá člověka a nabídne obnovu ze zálohy. Nejde o „restartuj vše, co spadne“, ale o přísně omezený zásah s pojistkami.

## Princip

1. **Uptime Kuma** hlídá službu a při výpadku (DOWN) pošle webhook do n8n.
2. **n8n** ověří token v hlavičce a rozhodne, jestli smí zasáhnout.
3. Smí-li, přes **Proxmox API** udělá jeden restart (reboot) kontejneru.
4. U služeb s `precheck` se před restartem ověří, jestli už neodpovídají; pokud ano, nic se nerestartuje. Jinak počká, znovu ověří službu (healthcheck) a výsledek pošle na **Discord**.
5. Cokoliv neočekávaného = **kritický alert pro člověka**, automat nic dalšího nedělá.

```
Kuma (DOWN) → webhook → n8n
   → je to DOWN? → whitelist + cooldown → stav CT v Proxmoxu
   → reboot CT → čekání → healthcheck
        ├─ OK        → Discord: info „služba zase běží“
        └─ nefunguje → Discord: KRITICKÉ, zasahuje člověk
```

## Pojistky (to nejdůležitější)

| Pravidlo | Proč |
|---|---|
| **Whitelist** monitorů, kterých se automat smí dotknout | nic neznámého se nerestartuje |
| **Jen reboot** běžícího a nezamčeného kontejneru | samoléčba nestartuje zastavené CT, nemaže, neobnovuje zálohu |
| **Cooldown** (výchozí 1 pokus za 60 min na službu) | žádná restartovací smyčka |
| **Jeden pokus**, žádné opakování | když to nepomohlo, je problém jinde |
| **Štítek `udrzba`** na kontejneru | při práci na serveru automat nezasahuje |
| **Minimální práva** API tokenu (jen `VM.Audit` + `VM.PowerMgmt` na vybrané kontejnery) | token samoléčby nemůže obnovit zálohu |
| Každá chyba (API, healthcheck, zamčeno, mimo whitelist) | vede na kritický alert, ne na další akci |
| **Bez zálohy naslepo** | obnova dat je vždy rozhodnutí člověka |

## Obnova ze zálohy (jen po potvrzení)

Když restart a následný healthcheck selžou, spustí se druhé workflow (`restore-workflow.json`):

1. Najde poslední zálohu kontejneru na NASu.
2. Pošle na Discord zprávu s odkazem na formulář, platí 24 h.
3. Po zadání čísla kontejneru zazálohuje současný stav, kontejner zastaví, obnoví se stejnou IP, spustí a zkontroluje healthcheckem.
4. Když některý krok selže, pošle hlášení na Discord a zkusí kontejner znovu zapnout.

Pojistky: jen kontejnery uvedené v `ALLOWED` (uzel „Pick backup“), samostatný API token, bez potvrzení se nic nestane. **Změny od poslední zálohy se ztratí.** Formulář nemá vlastní přihlášení: n8n nech dostupné jen z domácí sítě nebo VPN a Discord kanál soukromý.

Práva tokenu pro obnovu: role s `VM.Audit`, `VM.PowerMgmt`, `VM.Backup` na vybraných kontejnerech, `PVEDatastoreUser` na úložišti záloh i kontejnerů a `PVESDNUser` na síti kontejneru (bez toho obnova skončí 403 až po zastavení kontejneru).

**Stav testů:** workflow obnovy prošlo celé na testovacím kontejneru. Jeho spuštění ze samoléčby a větev při selhání zatím otestované nejsou.

## Co je potřeba

- Uptime Kuma (notifikace typu Webhook, vlastní hlavička s tajným tokenem)
- n8n (workflow v `workflow.json`)
- Proxmox VE s uživatelem a API tokenem s omezenou rolí
- Discord, dva webhooky (info a kritické)

## Nasazení (stručně)

1. **Proxmox:** vytvoř roli s právy `VM.Audit` a `VM.PowerMgmt`, uživatele a API token. Pokud má token zapnutou separaci práv (privsep), přidej ACL **uživateli i tokenu** a jen na vybrané kontejnery.
2. **n8n:** naimportuj `workflow.json`. Vytvoř přihlašovací údaje:
   - Header Auth pro webhook (hlavička s tajným tokenem z Kumy),
   - Header Auth pro Proxmox (`Authorization: PVEAPIToken=uživatel!token=tajemství`),
   - dva Discord webhooky (info, kritické).
3. **Workflow:** v uzlu „Whitelist + cooldown“ vyplň `TARGETS`: ID monitoru z Kumy → číslo kontejneru, název a adresa healthchecku. Uprav adresu Proxmoxu a jméno uzlu v URL.
4. **Kuma:** přidej notifikaci Webhook (URL z n8n, JSON, hlavička s tokenem) a zapni ji u vybraných monitorů.
5. **Otestuj na testovacím kontejneru** (např. nginx), ne na ostré službě.

## Údržba

- **Štítek `udrzba`** na kontejneru v Proxmoxu vypne zásah automatu pro tento kontejner.
- Případně použij režim údržby v Kumě, nebo workflow na chvíli deaktivuj.

## Doporučený test

1. Testovací kontejner s jednoduchou službou a vlastním monitorem v Kumě.
2. Zastav službu → očekávej jeden reboot, healthcheck OK, zprávu na Discordu.
3. Rozbij službu natrvalo (např. zamaskuj) → očekávej reboot a **kritický alert**, žádný další pokus.
4. Zopakuj výpadek do hodiny → očekávej alert (cooldown), žádný restart.
5. Nastav štítek `udrzba` → očekávej alert, žádný restart.

## Poučení ze stavby

- API token se zapnutou separací práv potřebuje ACL i na samotného uživatele, jinak Proxmox vrací „Permission check failed“.
- V n8n Header Auth musí být *Name* `Authorization` a *Value* celý řetězec tokenu. Prohozená pole dávají chybu neplatné hlavičky.
- Cooldown se spotřebuje i neúspěšným pokusem, při ladění ho dočasně sniž.
- Healthcheck musí jít stejnou cestou, kterou službu používají uživatelé, jinak hlídáš něco jiného.

## Soubory

- `workflow.json`: workflow samoléčby bez přihlašovacích údajů. Zástupné hodnoty `PROXMOX_HOST`, `PVE_NODE`, `MONITOR_ID_1`, `CT_ADDRESS`, `RESTORE_WORKFLOW_ID` a `ERROR_WORKFLOW_ID` nahraď svými.
- `restore-workflow.json`: obnova ze zálohy. Nahraď i `BACKUP_STORAGE` a `N8N_HOST`.
- `error-workflow.json`: hlášení na Discord, když spadne samo workflow.

## Bezpečnost

V repozitáři nejsou žádná hesla, tokeny ani webhook URL. Tajné údaje patří jen do úložiště přihlašovacích údajů v n8n.
