<h1 align="center">Perimeter</h1>

<p align="center">
  <b>A tidy Windows desktop, without moving a single file.</b><br>
  Translucent zones on your desktop that group your icons, live folder windows, sorting rules and one-click hiding.
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/aphlox/perimeter-releases?label=download&sort=semver"></a>
  <img alt="Windows 10 1903+ / 11" src="https://img.shields.io/badge/Windows-10%201903%2B%20%7C%2011-0078D4">
  <img alt="x64 and ARM64" src="https://img.shields.io/badge/arch-x64%20%7C%20ARM64-555">
  <img alt="Status: beta" src="https://img.shields.io/badge/status-beta-orange">
</p>

<p align="center"><a href="#türkçe">Türkçe için aşağı kaydırın</a></p>

---

> **This repository contains release files only** — the MSI installers, their checksums and `latest.json`, the
> manifest Perimeter reads to tell you a new version is out. The source code is kept private for now.

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Download and install](#download-and-install)
- [First steps](#first-steps)
- [Updating](#updating)
- [Uninstalling](#uninstalling)
- [Privacy](#privacy)
- [Your files are safe](#your-files-are-safe)
- [Troubleshooting](#troubleshooting)
- [Reporting a problem](#reporting-a-problem)
- [Türkçe](#türkçe)

## Features

- **Zones on the desktop** — translucent, resizable areas that live on the desktop layer, behind all windows.
  Drag icons in; move, resize, rename, roll up to the title bar, add tabs, pick colours and opacity.
- **Folder Windows** — show any folder (local, OneDrive, network) live on the desktop, with icon, list and details
  views and a filter such as `*.pdf;*.zip`.
- **Sorting rules** — new desktop items go to the right zone automatically (by extension, name, shortcut target,
  dates or size). *Organize by type* sets up sensible zones in one step.
- **Quick-hide** — double-click an empty spot on the desktop to hide every zone and icon; double-click again to bring
  them back.
- **Overlay** — press **Ctrl+Alt+Space** to bring your zones above all windows, then go straight back.
- **Snapshots, export and import** — automatic layout snapshots, and layouts you can move to another PC.
- **Survives real life** — Explorer restarts, reboots, sleep, and monitor or resolution changes.
- **English and Turkish**, switchable without a restart.
- **Light on resources** — about 0 % CPU when idle and under 100 MB of memory with ten zones.

## Requirements

| | |
|---|---|
| Windows | Windows 10 version 1903 or later, or Windows 11 |
| Processor | x64 (Intel/AMD) or ARM64 |
| Rights | No administrator rights needed |
| Runtime | Nothing to install — .NET is included in the installer |

## Download and install

1. Open the **[latest release](../../releases/latest)** and download the MSI for your PC:

   | File | For |
   |---|---|
   | `Perimeter-<version>-win-x64.msi` | Almost every PC (Intel or AMD processor) |
   | `Perimeter-<version>-win-arm64.msi` | ARM PCs (for example Snapdragon laptops) |

   Not sure? Open **Settings › System › About** and look at *System type*.

2. *(Optional)* Check the download against `SHA256SUMS.txt` from the same release:

   ```powershell
   Get-FileHash .\Perimeter-<version>-win-x64.msi -Algorithm SHA256
   ```

3. Run the MSI. It installs for your user only, into `%LocalAppData%\Programs\Perimeter`, with no administrator
   prompt. It adds a Start menu shortcut, starts Perimeter when setup finishes, and sets Perimeter to start when you
   sign in (you can turn that off in Settings › General).

4. **"Windows protected your PC"?** The installers are not code-signed yet, so Microsoft Defender SmartScreen may
   warn about an unrecognised app. Choose **More info**, then **Run anyway**. If the file was blocked after download,
   right-click it › **Properties** › tick **Unblock** › **OK**.

> On PCs with **Smart App Control** turned on, unsigned apps cannot be allowed one by one. Perimeter can only run
> there once releases are signed.

## First steps

1. Find the Perimeter icon in the notification area (system tray) and choose **New zone** or **Draw new zone…**.
2. Drag desktop icons into the zone. The first time, Perimeter asks whether it may move desktop icons under zones —
   this only changes where Explorer shows the icon, never the file.
3. Right-click a zone's title for its menu; double-click the title to rename it.
4. Open **Settings…** from the tray menu for language, startup, shortcuts, sorting rules and more.

## Updating

Perimeter checks for a new version at most once a day and shows a notification when one is available. Click it to
download the new MSI, then run it: it upgrades in place, keeps your zones and settings, and closes and restarts
Perimeter for you. You can also use **Settings › Advanced › Updates › Check now**, or turn the automatic check off
there.

Installing an older version over a newer one is blocked.

## Uninstalling

**Settings › Apps › Installed apps › Perimeter › Uninstall** (Windows 10: *Apps & features*). No administrator
prompt appears.

The uninstaller closes Perimeter first, so every desktop icon comes back on screen, then removes the program, its
Start menu shortcut and its sign-in entry. **Your zones and settings are kept** (`%AppData%\Perimeter` and
`%LocalAppData%\Perimeter`), so reinstalling brings them back. To remove them as well, delete those two folders by
hand after uninstalling.

## Privacy

- No account, no telemetry, no analytics.
- The only network request is the update check: one plain download of
  `releases/latest/download/latest.json` from this repository, at most once a day. It sends no identifiers and no
  cookies, only the header `User-Agent: Perimeter/<version>`. As with any web request, GitHub sees your IP address.
- Turn it off in **Settings › Advanced › Updates**.
- Logs stay on your PC in `%LocalAppData%\Perimeter\logs` (seven days are kept).

## Your files are safe

Perimeter never moves, renames or deletes your files. Zones only change **where Explorer draws an icon**. When
Perimeter exits, every icon returns to the desktop. **Restore all desktop icons** in the tray menu does the same at
any time.

## Troubleshooting

| Problem | What to do |
|---|---|
| Icons missing from the desktop after a crash or power cut | Start Perimeter again, then tray › **Exit**. Without Perimeter: right-click the desktop › **View** › turn on **Auto arrange icons** (this also rearranges your other icons). |
| "Shortcut already in use" | Another app owns Ctrl+Alt+Space. Open Settings › Overlay and press a different combination. |
| Zones off-screen after changing monitors | Tray › **Move all zones to primary monitor**, or restore a snapshot from tray › **Snapshots…**. |
| Setup is blocked | See step 4 of [Download and install](#download-and-install). |

Logs: tray › **Diagnostics** › **Open logs folder**.

## Reporting a problem

Please include:

- your Perimeter version (Settings › Advanced) and Windows version (`winver`);
- what you did, what you expected and what happened;
- today's log file from `%LocalAppData%\Perimeter\logs`. Logs contain file names from your desktop; remove anything
  you would rather not share.

Perimeter is beta software built by a single developer. Thank you for testing it.

---

## Türkçe

> **Bu depoda yalnızca sürüm dosyaları bulunur:** MSI kurulum dosyaları, sağlama toplamları ve Perimeter'in yeni
> sürümü haber vermek için okuduğu `latest.json`. Kaynak kod şimdilik gizlidir.

### Özellikler

- **Masaüstünde bölgeler:** Simgelerinizi gruplayan, tüm pencerelerin arkasında masaüstünde duran yarı saydam,
  boyutlandırılabilir alanlar. Taşıyın, yeniden adlandırın, başlığa kadar katlayın, sekme ekleyin, renk seçin.
- **Klasör pencereleri:** Herhangi bir klasörü masaüstünde canlı gösterin; simge, liste ve ayrıntı görünümü ve
  `*.pdf;*.zip` gibi filtrelerle.
- **Sıralama kuralları:** Masaüstüne gelen yeni öğeler kendiliğinden doğru bölgeye gider. *Türe göre düzenle* tek
  adımda bölgeleri hazırlar.
- **Hızlı gizleme:** Masaüstünde boş bir yere çift tıklayınca tüm bölgeler ve simgeler gizlenir, tekrar çift
  tıklayınca geri gelir.
- **Üstte gösterme:** **Ctrl+Alt+Space** bölgelerinizi tüm pencerelerin üstüne getirir.
- **Anlık görüntüler, dışa ve içe aktarma**, Explorer yeniden başlamaları, yeniden başlatma, uyku ve monitör
  değişikliklerine dayanıklılık.
- **Türkçe ve İngilizce**, yeniden başlatmadan değiştirilebilir.

### Gereksinimler

Windows 10 sürüm 1903 veya üstü ya da Windows 11; x64 veya ARM64 işlemci. Yönetici izni ve ayrıca .NET kurulumu
gerekmez.

### İndirme ve kurulum

1. **[En son sürümden](../../releases/latest)** bilgisayarınıza uygun MSI'ı indirin. Bilgisayarların çoğu için
   `win-x64`, ARM (Snapdragon) bilgisayarlar için `win-arm64`. Emin değilseniz **Ayarlar › Sistem › Hakkında ›
   Sistem türü**'ne bakın.
2. MSI'ı çalıştırın. Yalnızca sizin kullanıcınıza kurulur, yönetici izni sorulmaz. Başlat menüsüne eklenir,
   kurulum bitince açılır ve oturum açtığınızda kendiliğinden başlar (Ayarlar › Genel'den kapatabilirsiniz).
3. **"Windows bilgisayarınızı korudu"** uyarısı çıkarsa: kurulum dosyaları henüz imzalı değil. **Ek bilgi › Yine de
   çalıştır** seçin. Dosya engellendiyse sağ tık › **Özellikler** › **Engellemeyi kaldır** › **Tamam**.

### Güncelleme

Perimeter günde en fazla bir kez yeni sürüm olup olmadığına bakar ve varsa bildirim gösterir. Bildirime tıklayıp yeni
MSI'ı indirin ve çalıştırın: sürüm yerinde yükseltilir, bölgeler ve ayarlar korunur. **Ayarlar › Gelişmiş ›
Güncellemeler**'den elle kontrol edebilir veya otomatik kontrolü kapatabilirsiniz.

### Kaldırma

**Ayarlar › Uygulamalar › Yüklü uygulamalar › Perimeter › Kaldır.** Kaldırıcı önce Perimeter'i kapatır, böylece tüm
simgeler masaüstüne döner. Ardından programı, Başlat menüsü kısayolunu ve oturum açılışı kaydını siler. **Bölgeleriniz
ve ayarlarınız silinmez.** Onları da silmek isterseniz kaldırdıktan sonra `%AppData%\Perimeter` ve
`%LocalAppData%\Perimeter` klasörlerini elle silin.

### Gizlilik ve dosyalarınız

- Hesap, telemetri veya analiz yok. Tek ağ isteği günde en fazla bir kez yapılan güncelleme kontrolüdür ve
  kimlik bilgisi göndermez. Ayarlar › Gelişmiş › Güncellemeler'den kapatılabilir.
- Perimeter dosyalarınızı asla taşımaz, yeniden adlandırmaz veya silmez; yalnızca simgenin nerede gösterildiğini
  değiştirir. Perimeter kapanınca tüm simgeler masaüstüne döner.

### Sorun bildirme

Perimeter sürümünü (Ayarlar › Gelişmiş), Windows sürümünü (`winver`), ne yaptığınızı ve ne olduğunu, ayrıca
`%LocalAppData%\Perimeter\logs` içindeki bugünün log dosyasını gönderin. Loglarda masaüstünüzdeki dosya adları
bulunur; paylaşmak istemediklerinizi silebilirsiniz.

---

<sub>License: not yet chosen. Until a license is published, the installers are provided for personal testing only.</sub>
