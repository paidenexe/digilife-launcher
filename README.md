# DigiLife OS — Retro V-Pet Android Launcher

```text
╔══════════════════════════════════════════════════════════════════════╗
║  SYS // TTY1  ::  DigiLife OS — Virtual Pet & Cyber Launcher         ║
║  STATUS       ::  Public Beta                                        ║
║  STYLE        ::  Pixel-Brutalism · Retro Sprites · 8-Bit Chiptune   ║
║  PRIVACY      ::  100% Offline Core · Zero Ads · Zero Tracking       ║
╚══════════════════════════════════════════════════════════════════════╝
```

**[ 🇩🇪 Deutsch ](#-deutsch--übersicht--installation) · [ 🇬🇧 English ](#-english--overview--installation) · [ 📦 Download (Releases) ](https://github.com/paidenexe/digilife-launcher/releases)**

<!-- Optional: Hier später Screenshots nebeneinander einfügen, z.B.:
<p align="center">
  <img src="screenshots/home.png" width="24%" />
  <img src="screenshots/stats.png" width="24%" />
  <img src="screenshots/dex.png" width="24%" />
  <img src="screenshots/patrol.png" width="24%" />
</p>
-->

---

## 🇩🇪 Deutsch — Übersicht & Installation

**DigiLife OS** verwandelt dein Android-Smartphone in ein vollwertiges **Digivice & Virtual Pet** direkt auf deinem Homescreen – kombiniert mit einem schnellen, ablenkungsfreien **Cyber-Launcher** im kantigen Retro-Pixel-Look mit eigenem 8-Bit-Soundtrack.

### Was dich erwartet

* **Lebendiger Homescreen & Sperrbildschirm:** Dein Partner lebt direkt auf deinem Startbildschirm (inkl. Tag-/Nachtrhythmus, Live-Wetter mit Regen & Schnee, App-Drawer mit Ordnern & smarten Favoriten sowie optionalem **Sperrbildschirm-Live-Wallpaper**).
* **Riesiger Digidex & X-Antibody-System:** Über **670 Einträge** vom Digitama bis **Mega+** (inkl. Jogress-Fusionen und über 100 **X-Antibody-Formen** durch das X-Virus-System).
* **Schritte = Energie:** Deine täglichen Schritte im echten Leben laden deine Energie für Futter, Pflege und gezieltes Werte-Training auf – gekoppelt an deinen realen Smartphone-Akku und ein Zuneigungssystem.
* **Storage & Generationen-Chronik:** Bis zu 2 aktive Partner gleichzeitig auf dem Homescreen, verlustfreies Einfrieren im **[USB Stick]** und ein Generationen-Erbe für verstorbene Partner.
* **DigiPatrol & Lokales DataCross:** Bestreite 20 aufsteigende PvE-Etappen oder triff andere Tamer in deiner Nähe lokal per **Bluetooth LE (StreetPass & Live-PvP)** und **QR-Code**.
* **100 % Privat & Offline:** Deutsch & Englisch direkt umschaltbar, lokales 1-Klick-Backup (`Download/`) – **keine Werbung, kein Konto, kein Tracking** *(einzige optionale Online-Funktion ist die anonyme Wetterabfrage)*.

---

### Installation & Update-Anleitung (DE)

1. **APK herunterladen & installieren:**
   * Lade **`digilife-launcher-v0.9.1217-BabyI.apk`** aus dem Bereich **[Releases](https://github.com/paidenexe/digilife-launcher/releases)** herunter und öffne die Datei auf deinem Android-Gerät (**Android 8.0 / API 26 oder neuer**).
   * **Unbekannte Apps zulassen:** Falls Android beim Öffnen der APK danach fragt, erlaube deinem Browser oder Dateimanager einmalig **„Unbekannte Apps installieren“** (*„Dieser Quelle vertrauen“*).
   * **Google Play Protect (Wichtig bei Blockierung):** Da DigiLife OS ein vollwertiger Launcher mit System-Berechtigungen und neuem Community-Zertifikat außerhalb des Play Stores ist, blockiert **Google Play Protect** die Installation auf aktuellen Android-Geräten häufig komplett (auch ohne *„Trotzdem installieren“*-Option).
     * **Lösung:** Öffne den **Google Play Store** → tippe oben rechts auf dein **Profilbild** → **Play Protect** → oben rechts auf das **Zahnrad-Symbol ⚙️** und **pausiere / deaktiviere** *„Apps mit Play Protect scannen“* kurz für die Installation. *(Direkt nach der Installation kannst du Play Protect wieder aktivieren).*
   * **Samsung-Geräte (One UI 6+):** Falls zusätzlich Samsungs *„Automatische Sperre“ (Auto Blocker)* aktiv ist, deaktiviere diese kurz unter *Android-Einstellungen → Sicherheit und Datenschutz → Automatische Sperre*.
2. **Als Startbildschirm festlegen:**
   * Drücke die Home-Taste oder öffne *Android-Einstellungen → Apps → Standard-Apps → Start-App* und wähle **DigiLife Launcher**.
   * *Optional:* Aktiviere unter `[10. SETTINGS] → 4. SYSTEM & DIENSTE → [ SPERRBILDSCHIRM LIVE-WALLPAPER ]` zusätzlich das Live-Wallpaper für das Sperrbildschirm-Lite-HUD.
3. **Empfohlene Berechtigungen:**
   * **Körperliche Aktivität (`ACTIVITY_RECOGNITION`):** Pflicht für den Hardware-Schrittzähler (`1 Schritt = 1 EN`).
   * **Benachrichtigungen (`POST_NOTIFICATIONS`, Android 13+):** Für Standby-Meldungen deines ★ Leaders bei Hunger, Krankheit, Patrol oder fälliger Digitation.
   * **Bluetooth / Standort (optional):** Nur erforderlich, wenn du lokales **BLE-DataCross** mit Tamern in deiner Nähe nutzt.
   * **Benachrichtigungszugriff (optional, für Top-Widget):** Falls Android 13+ bei Sideload-APKs *„Eingeschränkte Einstellung“* anzeigt: Öffne in `[10. SETTINGS]` zuerst **`[ 1. APP-INFO ÖFFNEN (⋮ -> ZULASSEN) ]`**, tippe oben rechts auf `⋮ → Eingeschränkte Einstellungen zulassen` und aktiviere danach den Zugriff.

> [!IMPORTANT]
> **Wichtiger Hinweis zu Backups & Umstieg von älteren Debug-APKs:**
> Ab **`v0.9.1217 [BabyI]`** wird DigiLife OS mit einem **dauerhaften Release-Keystore** signiert.
> * **Falls du bisher eine frühere `debug`-APK installiert hattest:** Exportiere **vor** der Deinstallation unter `[10. SETTINGS] → 5. SYSTEM-BACKUP / DATENTRANSFER` dein Backup (`digilife_backup_YYYY-MM-DD_HHmm.json` landet sicher unter `Download/`), deinstalliere die alte Debug-App, installiere `digilife-launcher-v0.9.1217-BabyI.apk` und stelle deinen Spielstand mit einem Tipp wieder her.
> * **Zukünftige Release-Updates (`v0.9.x+`):** Können dank festem Release-Keystore direkt über die bestehende Installation aktualisiert werden. Ein kurzes JSON-Backup vor großen Versionssprüngen wird dennoch immer empfohlen.

---

### Fan-Projekt-Disclaimer (DE)

**DigiLife OS** ist ein kostenloses, **nicht-kommerzielles Fan-Projekt** von Fans für Fans. Dieses Projekt steht in **keinerlei Verbindung** zu Bandai, Bandai Namco, Toei Animation oder Akiyoshi Hongo und wird von diesen weder unterstützt noch lizenziert. *Digimon* sowie alle zugehörigen Namen, Kreaturen und Marken sind Eigentum ihrer jeweiligen Rechteinhaber.

---
---

## 🇬🇧 English — Overview & Installation

**DigiLife OS** turns your Android phone into a full **Digivice & Virtual Pet** right on your home screen — paired with a fast, distraction-free **Cyber Launcher** featuring sharp retro pixel aesthetics and a procedural 8-bit soundtrack.

### Key Features

* **Living Home & Lock Screen:** Your partner lives directly on your home screen (with day/night cycles, live weather effects like rain & snow, an organized app drawer with smart favorites, and an optional **Lock Screen Live Wallpaper**).
* **Massive Digidex & X-Antibody System:** Over **670 entries** from Digitama up to **Ultimate+ / Mega+** (including Jogress fusions and 100+ **X-Antibody forms** triggered via the X-Virus mechanic).
* **Steps = Energy:** Your real-world daily steps power feeding, care, and targeted stat training — tied to your phone's battery rhythm and an affection system.
* **Storage & Lineage Chronicle:** Run up to 2 partners on your home screen, freeze backups losslessly on your **[USB Stick]**, and pass down training bonuses across generations.
* **DigiPatrol & Local DataCross:** Clear 20 progressive PvE stages or connect locally with nearby Tamers via **Bluetooth LE (StreetPass & Live PvP)** and **QR codes**.
* **100% Private & Offline:** Live German/English language toggle and 1-click local backups (`Download/`) — **no ads, no accounts, no tracking** *(the only optional network request is anonymous weather data)*.

---

### Installation & Update Guide (EN)

1. **Download & Install APK:**
   * Download **`digilife-launcher-v0.9.1217-BabyI.apk`** from the **[Releases](https://github.com/paidenexe/digilife-launcher/releases)** section and open it on your Android device (**Android 8.0 / API 26 or newer**).
   * **Install Unknown Apps:** When prompted, grant your browser or file manager the **"Install unknown apps"** permission (*"Allow from this source"*).
   * **Google Play Protect (Important if blocked):** Because DigiLife OS is a full home launcher requesting system-level permissions with a new community developer certificate outside the Play Store, **Google Play Protect** on recent Android versions may completely block the installation (without showing an *"Install anyway"* option).
     * **How to install:** Open the **Google Play Store** → tap your **Profile icon** (top right) → **Play Protect** → tap the **Settings gear ⚙️** (top right) and **pause / turn off** *"Scan apps with Play Protect"* during installation. *(You can turn Play Protect right back on once installed).*
   * **Samsung Devices (One UI 6+):** If Samsung's *"Auto Blocker"* is enabled, temporarily turn it off under *Android Settings → Security and privacy → Auto Blocker*.
2. **Set as Default Home App:**
   * Press your Home button or go to *Android Settings → Apps → Default apps → Home app* and select **DigiLife Launcher**.
   * *Optional:* Enable `[10. SETTINGS] → 4. SYSTEM & SERVICES → [ LOCKSCREEN LIVE WALLPAPER ]` to activate the Lockscreen Lite HUD.
3. **Recommended Permissions:**
   * **Physical Activity (`ACTIVITY_RECOGNITION`):** Required for hardware step counting (`1 step = 1 EN`).
   * **Notifications (`POST_NOTIFICATIONS`, Android 13+):** Enables standby ★ Leader alerts for hunger, sickness, Patrol, and pending evolutions.
   * **Bluetooth / Nearby Devices (optional):** Only needed if you use local **BLE DataCross**.
   * **Notification Access (optional, for Top Widget):** On Android 13+, sideloaded APKs require unlocking restricted settings first: tap **`[ 1. OPEN APP INFO (⋮ -> ALLOW) ]`** inside `[10. SETTINGS]`, open the top-right `⋮` menu → *Allow restricted settings*, then enable Notification Access.

> [!IMPORTANT]
> **Backups & Migrating from Earlier Debug APKs:**
> Starting with **`v0.9.1217 [BabyI]`**, DigiLife OS is signed with a **permanent release keystore**.
> * **If you previously tested an older `debug` APK:** Before uninstalling, go to `[10. SETTINGS] → 5. SYSTEM BACKUP / DATA TRANSFER` and tap **`[ CREATE BACKUP ]`** (writes `digilife_backup_YYYY-MM-DD_HHmm.json` into `Download/`). Then uninstall the old debug build, install `digilife-launcher-v0.9.1217-BabyI.apk`, and restore your save in one tap.
> * **Future Release Updates (`v0.9.x+`):** Can be installed directly on top of your existing release build without uninstalling. Exporting a quick JSON backup before major updates is still good practice.

---

### Fan Project Disclaimer (EN)

**DigiLife OS** is a free, **non-commercial fan project** created out of love for virtual pets. It is **not affiliated with, endorsed, sponsored, or licensed by** Bandai, Bandai Namco, Toei Animation, or Akiyoshi Hongo. *Digimon* and all related characters, names, and trademarks belong to their respective owners.
