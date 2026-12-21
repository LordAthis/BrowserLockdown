# BrowserLockdown

**Böngésző biztonsági / privacy beállítások egységes gyűjteménye**

Cél: egy helyen tartani a népszerű böngészők (Brave, később Chrome, Edge, Firefox stb.) debloat és hardening beállításait, Windows és Linux alatt egyaránt.

------------------------------

### Jelenlegi állapot (1. lépés): Minden böngésző beállítása, hangolása: **Brave** és a többi összevonva a korábbi külön repókból, egyenlőre kicsit ömlesztve!!!

------------------------------

## Struktúra

```
BrowserLockdown/
├── README.md
├── LICENSE                          (MIT)
├── Brave/
│   ├── Windows/
│   │   ├── cleanbrave.reg           ← Teljes debloat (ajánlott)
│   │   ├── Brave_Debloat_Minimal.reg← Minimális változat (Rewards/Wallet/VPN/AI)
│   │   └── Check-BraveRegistry.ps1  ← Ellenőrző script
│   └── Linux/
│       └── cleanbrave.json          ← Policy fájl (Debian/Ubuntu és társai)
├── Common/
│   ├── chrome-portable-to-brave-win.md
│   └── disable-autoplay-browser.md
└── docs/                            ← Forrásanyagok, referencia PDF-ek
```

---

## Brave – Windows

### Gyors használat (ajánlott)

1. Töltsd le a `Brave/Windows/cleanbrave.reg` fájlt.
2. Jobb klikk → **Merge** / Egyesítés (rendszergazdaként).
3. Indítsd újra a Brave-et (`brave://restart`).
4. Ellenőrzés: címsorba `brave://policy` → a beállításoknak „OK” státusszal kell megjelenniük.

### Minimális változat

Ha csak a legfeltűnőbb funkciókat (Rewards, Wallet, VPN, AI Chat) akarod kikapcsolni:
- használd a `Brave_Debloat_Minimal.reg` fájlt.

### Ellenőrzés PowerShell-lel

```powershell
# Rendszergazdaként
.\Brave\Windows\Check-BraveRegistry.ps1
```

### Mit kapcsol ki a teljes `cleanbrave.reg`?

| Kategória | Példák |
|-----------|--------|
| Brave saját funkciók | Rewards, Wallet, VPN, AI Chat |
| Adatküldés / telemetry | Cloud Reporting, Metrics, Heartbeat, Safe Browsing extra reporting |
| Kényelmi / tracking | Password Manager, Autofill kártyák, Shopping List, Parcel Tracking, Quick Answers |
| Egyéb | Guest Mode, Sign-in kényszer, Background Mode, Default browser felajánlás |
| Engedélyek | Geolocation, Notifications, Sensors, Serial → „Kérdezzen” (2) |
| Kiegészítők | Manifest V2 támogatás engedélyezve (régi uBlock stb. miatt) |

---

## Brave – Linux (Debian / Ubuntu és társai)

1. Hozd létre a policy mappát:
   ```bash
   sudo mkdir -p /etc/brave/policies/managed/
   ```
2. Másold be a JSON fájlt:
   ```bash
   sudo cp Brave/Linux/cleanbrave.json /etc/brave/policies/managed/
   sudo chown root:root /etc/brave/policies/managed/cleanbrave.json
   sudo chmod 644 /etc/brave/policies/managed/cleanbrave.json
   ```
3. Indítsd újra a Brave-et.
4. Ellenőrzés: `brave://policy`

**Megjegyzés:** Flatpak-os Brave esetén extra jogosultság kellhet az `/etc/brave` olvasásához (Flatseal vagy `flatpak override`).

---

## Common anyagok

- `chrome-portable-to-brave-win.md` – Chrome Portable profil és jelszavak átvitele Brave-be
- `disable-autoplay-browser.md` – Automatikus lejátszás kikapcsolása Chrome, Edge, Brave, Firefox alatt

---

## Honnan jött ez a tartalom?

| Eredeti repo | Ami bekerült |
|--------------|--------------|
| CleanBrave_WinReg | `cleanbrave.reg` + `Check-BraveRegistry.ps1` |
| CleanBrave_Debian | `cleanbrave.json` |
| BraveDebloatVarians1 | Minimális `.reg` + README logika |
| BrowserLockdown (régi) | Common markdownok + docs PDF-ek + LICENSE |

A régi különálló Brave-repók ezután nyugodtan törölhetők / archive-olhatók.

---

## Következő lépések (terv)

- [ ] Chrome enterprise policy / registry hardening
- [ ] Microsoft Edge policy
- [ ] Firefox `policies.json`
- [ ] Opcionális: egységes telepítő script (Windows + Linux)
- [ ] RTS modulba kötés
- [ ] AutoplayDisable_onBrowser

---


# CleanBrave
Debloat Brave using Windows Registry

## 🔒 Disabled Features

The following Brave features are explicitly disabled:

| Feature                         | Registry Key                       | Status    |
|---------------------------------|------------------------------------|-----------|
| Brave Rewards                   | `BraveRewardsDisabled`            | Disabled  |
| Brave Wallet                    | `BraveWalletDisabled`             | Disabled  |
| Brave VPN                       | `BraveVPNDisabled`                | Disabled  |
| Brave AI Chat                   | `BraveAIChatEnabled`              | Disabled  |
| Google Drive Integration        | `DriveDisabled`                   | Disabled  |
| Password Manager                | `PasswordManagerEnabled`          | Disabled  |
| Password Sharing                | `PasswordSharingEnabled`          | Disabled  |
| Password Leak Detection         | `PasswordLeakDetectionEnabled`    | Disabled  |
| Quick Answers                   | `QuickAnswersEnabled`             | Disabled  |
| Parcel Tracking                 | `ParcelTrackingEnabled`           | Disabled  |
| Shopping List                   | `ShoppingListEnabled`             | Disabled  |
| Guest Mode                      | `BrowserGuestModeEnabled`         | Disabled  |
| Browser Sign-in                 | `BrowserSignin`                   | Disabled  |
| Built-in DNS Client             | `BuiltInDnsClientEnabled`         | Disabled  |
| Set as Default Browser          | `DefaultBrowserSettingEnabled`    | Disabled  |
| Background Mode                 | `BackgroundModeEnabled`           | Disabled  |
| Autofill Credit Cards           | `AutofillCreditCardEnabled`       | Disabled  |

---

## 🔍 Telemetry & Reporting

All telemetry, reporting, and device data sharing settings are disabled:

| Functionality                      | Registry Key                           | Status    |
|------------------------------------|----------------------------------------|-----------|
| Cloud Reporting                    | `CloudReportingEnabled`               | Disabled  |
| Safe Browsing Extended Reporting   | `SafeBrowsingExtendedReportingEnabled`| Disabled  |
| Safe Browsing Surveys              | `SafeBrowsingSurveysEnabled`          | Disabled  |
| Deep Scanning                      | `SafeBrowsingDeepScanningEnabled`     | Disabled  |
| Metrics & Heartbeats               | `DeviceMetricsReportingEnabled`, `HeartbeatEnabled`, `DeviceActivityHeartbeatEnabled`, `LogUploadEnabled` | Disabled |
| Device Activity & Inventory        | `ReportAppInventory`, `ReportDeviceActivityTimes`, `ReportDeviceAppInfo`, `ReportDeviceSystemInfo`, `ReportDeviceUsers` | Disabled |
| Website Telemetry                  | `ReportWebsiteTelemetry`              | Disabled  |
| General Metrics Reporting          | `MetricsReportingEnabled`             | Disabled  |

---

## ⚙️ Default Permissions (Prompt or Block)

These default settings control how Brave handles specific browser API permissions:

| API / Setting              | Registry Key                     | Value | Description        |
|----------------------------|----------------------------------|--------|--------------------|
| Geolocation                | `DefaultGeolocationSetting`     | `2`    | Ask on use         |
| Notifications              | `DefaultNotificationsSetting`   | `2`    | Ask on use         |
| Local Fonts                | `DefaultLocalFontsSetting`      | `2`    | Ask on use         |
| Sensors                    | `DefaultSensorsSetting`         | `2`    | Ask on use         |
| Serial Port Access         | `DefaultSerialGuardSetting`     | `2`    | Ask on use         |

---

## 🧩 Extensions

| Setting                        | Registry Key                         | Value | Description                                  |
|--------------------------------|--------------------------------------|--------|----------------------------------------------|
| Extension Manifest V2 Support | `ExtensionManifestV2Availability`    | `2`    | Allow legacy Manifest V2 extensions          |

---

## ✅ Notes

- All `dword:00000000` = Disabled
- All `dword:00000001` = Enabled
- All `dword:00000002` = Prompt (Ask) for permission
- Empty strings like `""` indicate no reporting endpoint configured

This configuration is intended to maximize user privacy and minimize online tracking or feature creep in Brave browser.



## Licenc

MIT License – lásd a `LICENSE` fájlt.

Copyright (c) 2026 LordAthis
