# BrowserLockdown

**Böngésző biztonsági / privacy beállítások egységes gyűjteménye**

Cél: egy helyen tartani a népszerű böngészők (Brave, később Chrome, Edge, Firefox stb.) debloat és hardening beállításait, Windows és Linux alatt egyaránt.

Jelenlegi állapot (1. lépés): **Brave** támogatás összevonva a korábbi külön repókból.

---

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

---

## Licenc

MIT License – lásd a `LICENSE` fájlt.

Copyright (c) 2026 LordAthis
