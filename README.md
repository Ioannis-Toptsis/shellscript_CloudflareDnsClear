<div align="center">

# 🧹 Cloudflare DNS Clear

**Deletes every DNS record of a Cloudflare zone in one go**

![Status](https://img.shields.io/badge/status-stable-2ea44f)
![Bash](https://img.shields.io/badge/Bash-script-4EAA25?logo=gnubash&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-API%20v4-F38020?logo=cloudflare&logoColor=white)
![License](https://img.shields.io/badge/license-free%20to%20use-blue)

[🇬🇧 English](#english) · [🇩🇪 Deutsch](#deutsch)

</div>

---

<a id="english"></a>

## 🇬🇧 English

### Overview

A small Bash script that fetches **all DNS records** of a Cloudflare zone via the Cloudflare API v4 and then deletes them. Handy after a domain import that created dozens of unwanted records.

> [!WARNING]
> **Destructive!** The script deletes **every** DNS record of the zone, without asking and without an undo. Export a backup first (see [Backup](#backup-en)).

### How it works

1. `GET /zones/{zone_id}/dns_records` fetches up to 500 records.
2. `jq` extracts all record IDs.
3. `DELETE /zones/{zone_id}/dns_records/{id}` removes each record.

### Requirements

- Bash (Linux, macOS, or WSL/Git Bash on Windows)
- [`curl`](https://curl.se/) and [`jq`](https://jqlang.github.io/jq/)
- Cloudflare zone ID, account email and Global API Key

### Getting started

```bash
git clone https://github.com/Ioannis-Toptsis/shellscript_CloudflareDnsClear.git
cd shellscript_CloudflareDnsClear
chmod +x script.sh
```

### Configuration

Fill in the three values at the top of `script.sh`:

| Variable | Description | Where to find it |
| --- | --- | --- |
| `ZONE_ID` | Zone (domain) to clear | Dashboard → domain → Overview (right sidebar) |
| `EMAIL` | Cloudflare account email | Account settings |
| `KEY` | Global API Key | My Profile → API Tokens → Global API Key |

Then run:

```bash
./script.sh
```

<a id="backup-en"></a>

### Backup

Export the zone before you run the script:

```bash
curl -s "https://api.cloudflare.com/client/v4/zones/${ZONE_ID}/dns_records/export" \
  -H "X-Auth-Email: ${EMAIL}" \
  -H "X-Auth-Key: ${KEY}" > backup.txt
```

You can restore it with the [import dialog](https://developers.cloudflare.com/dns/manage-dns-records/how-to/import-and-export/) in the Cloudflare dashboard.

### Security

The Global API Key grants full access to your whole Cloudflare account. Never commit it, and remove it from `script.sh` after use.

### Status & license

Finished and working. Provided without an explicit license, free to use at your own risk.

---

<a id="deutsch"></a>

## 🇩🇪 Deutsch

### Überblick

Ein kleines Bash-Skript, das **alle DNS-Einträge** einer Cloudflare-Zone über die Cloudflare API v4 abruft und anschließend löscht. Praktisch nach einem Domain-Import, der dutzende ungewollte Einträge angelegt hat.

> [!WARNING]
> **Destruktiv!** Das Skript löscht **alle** DNS-Einträge der Zone, ohne Rückfrage und ohne Rückgängig-Funktion. Vorher ein Backup exportieren (siehe [Backup](#backup-de)).

### Funktionsweise

1. `GET /zones/{zone_id}/dns_records` holt bis zu 500 Einträge.
2. `jq` zieht alle Record-IDs heraus.
3. `DELETE /zones/{zone_id}/dns_records/{id}` löscht jeden Eintrag.

### Voraussetzungen

- Bash (Linux, macOS oder WSL/Git Bash unter Windows)
- [`curl`](https://curl.se/) und [`jq`](https://jqlang.github.io/jq/)
- Cloudflare Zone-ID, Account-E-Mail und Global API Key

### Schnellstart

```bash
git clone https://github.com/Ioannis-Toptsis/shellscript_CloudflareDnsClear.git
cd shellscript_CloudflareDnsClear
chmod +x script.sh
```

### Konfiguration

Trage oben in `script.sh` die drei Werte ein:

| Variable | Beschreibung | Wo finde ich das? |
| --- | --- | --- |
| `ZONE_ID` | Zone (Domain), die geleert wird | Dashboard → Domain → Overview (rechte Seitenleiste) |
| `EMAIL` | E-Mail des Cloudflare-Accounts | Account-Einstellungen |
| `KEY` | Global API Key | Mein Profil → API Tokens → Global API Key |

Dann starten:

```bash
./script.sh
```

<a id="backup-de"></a>

### Backup

Exportiere die Zone, bevor du das Skript startest:

```bash
curl -s "https://api.cloudflare.com/client/v4/zones/${ZONE_ID}/dns_records/export" \
  -H "X-Auth-Email: ${EMAIL}" \
  -H "X-Auth-Key: ${KEY}" > backup.txt
```

Wiederherstellen kannst du sie über den [Import-Dialog](https://developers.cloudflare.com/dns/manage-dns-records/how-to/import-and-export/) im Cloudflare-Dashboard.

### Sicherheit

Der Global API Key gibt vollen Zugriff auf deinen gesamten Cloudflare-Account. Niemals committen und nach der Nutzung wieder aus `script.sh` entfernen.

### Status & Lizenz

Fertig und funktioniert. Ohne ausdrückliche Lizenz frei nutzbar, auf eigene Verantwortung.

---

<div align="center">
<sub>Made with ❤️ by <b>Ioannis Toptsis (Janni)</b> · <a href="https://janni.fun">janni.fun</a> · <a href="https://janni.fun/discord">Discord</a></sub>
</div>
