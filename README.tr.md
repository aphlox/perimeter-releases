<h1 align="center">Perimeter</h1>

<p align="center">
  <b>Tek bir dosyayı bile taşımadan düzenli bir Windows masaüstü.</b><br>
  Masaüstü simgelerinizi gruplayan yarı saydam bölgeler, canlı klasör pencereleri, sıralama kuralları ve tek tıkla gizleme.
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Son sürüm" src="https://img.shields.io/github/v/release/aphlox/perimeter-releases?label=indir&sort=semver"></a>
  <img alt="Windows 10 1903+ / 11" src="https://img.shields.io/badge/Windows-10%201903%2B%20%7C%2011-0078D4">
  <img alt="x64 ve ARM64" src="https://img.shields.io/badge/mimari-x64%20%7C%20ARM64-555">
  <img alt="Durum: beta" src="https://img.shields.io/badge/durum-beta-orange">
</p>

<p align="center">
  <a href="../../releases/latest"><b>Son sürümü indir</b></a> ·
  <a href="CHANGELOG.md">Yenilikler</a> ·
  <a href="README.md">English</a>
</p>

<p align="center">
  <img src="docs/screenshots/zone-programs.png" alt="Masaüstünde program kısayollarını gruplayan bir Perimeter bölgesi" width="438">
  <img src="docs/screenshots/zone-games.png" alt="Oyun kısayollarını gruplayan daha küçük bir bölge" width="441">
</p>

---

> **Bu depoda yalnızca sürüm dosyaları bulunur:** MSI kurulum dosyaları, sağlama toplamları ve Perimeter'ın yeni sürümü
> haber vermek için okuduğu `latest.json`. Kaynak kod şimdilik özeldir.

## İçindekiler

- [Özellikler](#özellikler)
- [Gereksinimler](#gereksinimler)
- [Kurulum](#kurulum)
- [Başlarken](#başlarken)
- [Güncelleme](#güncelleme)
- [Kaldırma](#kaldırma)
- [Gizlilik](#gizlilik)
- [Dosyalarınız güvende](#dosyalarınız-güvende)
- [Sorun giderme](#sorun-giderme)
- [Sorun bildirme](#sorun-bildirme)

## Özellikler

- **Masaüstünde bölgeler:** masaüstü katmanında, tüm pencerelerin arkasında duran yarı saydam, boyutlandırılabilir
  alanlar. Simgeleri içine sürükleyin; taşıyın, boyutlandırın, yeniden adlandırın, başlığa kadar toplayın, sekme
  ekleyin, renk ve saydamlık seçin.
- **Klasör pencereleri:** herhangi bir klasörü (yerel, OneDrive, ağ) masaüstünde canlı gösterir; simge, liste ve
  ayrıntılar görünümü ve `*.pdf;*.zip` gibi bir filtre vardır.
- **Sıralama kuralları:** yeni masaüstü öğeleri kendiliğinden doğru bölgeye gider (uzantı, ad, kısayol hedefi,
  tarih veya boyuta göre). **Türe göre düzenle…** uygun bölgeleri tek adımda kurar.
- **Hızlı gizleme:** masaüstünde boş bir yere çift tıklayınca tüm bölgeler ve simgeler gizlenir; yeniden çift
  tıklayınca geri gelir.
- **Öne getirme:** **Ctrl+Alt+Space** ile bölgeleriniz tüm pencerelerin üstüne gelir, sonra hemen geri dönersiniz.
- **Anlık görüntüler, dışa ve içe aktarma:** otomatik düzen yedekleri ve başka bir bilgisayara taşıyabileceğiniz
  düzenler.
- **Gerçek kullanıma dayanıklı:** Explorer'ın yeniden başlaması, yeniden başlatma, uyku ve monitör ya da çözünürlük
  değişiklikleri.
- **Türkçe ve İngilizce**, yeniden başlatmadan değiştirilebilir.
- **Kaynak dostu:** boştayken yaklaşık %0 işlemci ve on bölgeyle 100 MB'ın altında bellek.

<p align="center">
  <img src="docs/screenshots/settings-general.png" alt="Perimeter Ayarlar, Genel sayfası: dil, oturum açılışında başlatma, masaüstü sağ tık menüsü" width="640">
</p>

## Gereksinimler

| | |
|---|---|
| Windows | Windows 10 sürüm 1903 veya üstü ya da Windows 11 |
| İşlemci | x64 (Intel/AMD) veya ARM64 |
| Yetki | Yönetici izni gerekmez |
| Çalışma zamanı | Ayrıca bir şey kurmanız gerekmez; .NET kurulumun içindedir |

## Kurulum

1. **[Son sürüm](../../releases/latest)** sayfasını açın ve bilgisayarınıza uygun MSI dosyasını indirin:

   | Dosya | Kimin için |
   |---|---|
   | `Perimeter-<sürüm>-win-x64.msi` | Neredeyse tüm bilgisayarlar (Intel veya AMD işlemci) |
   | `Perimeter-<sürüm>-win-arm64.msi` | ARM bilgisayarlar (ör. Snapdragon dizüstüler) |

   Emin değil misiniz? **Ayarlar › Sistem › Hakkında** sayfasında *Sistem türü* satırına bakın.

2. *(İsteğe bağlı)* İndirdiğiniz dosyayı aynı sürümdeki `SHA256SUMS.txt` ile karşılaştırın:

   ```powershell
   Get-FileHash .\Perimeter-<sürüm>-win-x64.msi -Algorithm SHA256
   ```

3. MSI dosyasını çalıştırın. Yalnızca sizin kullanıcınız için `%LocalAppData%\Programs\Perimeter` klasörüne,
   yönetici izni istemeden kurulur. Başlat menüsüne kısayol ekler, kurulum bitince Perimeter'ı başlatır ve oturum
   açtığınızda başlayacak şekilde ayarlar (**Ayarlar › Genel**'den kapatabilirsiniz).

4. **"Windows bilgisayarınızı korudu" uyarısı mı çıktı?** Kurulum dosyaları henüz kod imzalı değil, bu yüzden
   Microsoft Defender SmartScreen tanınmayan bir uygulama uyarısı gösterebilir. **Ek bilgi**, ardından **Yine de
   çalıştır**'ı seçin. Dosya indirildikten sonra engellendiyse: sağ tıklayın › **Özellikler** › **Engellemeyi kaldır**
   kutusunu işaretleyin › **Tamam**.

> **Akıllı Uygulama Denetimi** açık olan bilgisayarlarda imzasız uygulamalara tek tek izin verilemez. Perimeter bu
> bilgisayarlarda ancak sürümler imzalandıktan sonra çalışabilir.

Sessiz kurulumda oturum açılışında başlatmayı istemiyorsanız:
`msiexec /i Perimeter-<sürüm>-win-x64.msi /passive AUTOSTART=0`

## Başlarken

1. Bildirim alanında (sistem tepsisi, gerekirse `^` okuna tıklayın) Perimeter simgesine sağ tıklayın ve **Yeni bölge**
   veya **Yeni bölge çiz…**'i seçin.
2. Masaüstü simgelerini bölgeye sürükleyin. İlk seferde Perimeter, masaüstü simgelerini bölgelerin altına
   taşıyıp taşıyamayacağını sorar. Bu yalnızca Explorer'ın simgeyi nerede gösterdiğini değiştirir, dosyayı asla.
3. Bölge menüsü için bölge başlığına sağ tıklayın; yeniden adlandırmak için başlığa çift tıklayın.
4. Dil, başlangıç, kısayollar, sıralama kuralları ve daha fazlası için tepsi menüsünden **Ayarlar…**'ı açın.

## Güncelleme

Perimeter yeni sürümü günde en fazla bir kez denetler ve yeni sürüm varsa bir bildirim gösterir. Bildirime tıklayıp
yeni MSI'yı indirin ve çalıştırın: yerinde yükseltir, bölgelerinizi ve ayarlarınızı korur, Perimeter'ı sizin yerinize
kapatıp yeniden başlatır. **Ayarlar › Gelişmiş › Güncellemeler › Şimdi denetle** ile elle de denetleyebilir ya da
otomatik denetimi oradan kapatabilirsiniz.

Yeni bir sürümün üzerine eski bir sürüm kurulamaz.

## Kaldırma

**Ayarlar › Uygulamalar › Yüklü uygulamalar › Perimeter › Kaldır** (Windows 10: *Uygulamalar ve özellikler*). Yönetici
izni istenmez.

Kaldırıcı önce Perimeter'ı kapatır, böylece tüm masaüstü simgeleri ekrana geri döner; ardından programı, Başlat
menüsü kısayolunu ve oturum açılışı kaydını siler. **Bölgeleriniz ve ayarlarınız korunur** (`%AppData%\Perimeter`
ve `%LocalAppData%\Perimeter`), yeniden kurduğunuzda geri gelir. Bunları da silmek isterseniz kaldırdıktan sonra
bu iki klasörü elle silin.

## Gizlilik

- Hesap yok, telemetri yok, analiz yok.
- Tek ağ isteği güncelleme denetimidir: bu depodan `releases/latest/download/latest.json` dosyasının günde en fazla
  bir kez indirilmesi. Hiçbir kimlik bilgisi veya çerez göndermez, yalnızca `User-Agent: Perimeter/<sürüm>` başlığı
  vardır. Her web isteğinde olduğu gibi GitHub IP adresinizi görür.
- **Ayarlar › Gelişmiş › Güncellemeler**'den kapatabilirsiniz.
- Günlükler bilgisayarınızda, `%LocalAppData%\Perimeter\logs` klasöründe kalır (son yedi gün tutulur).

## Dosyalarınız güvende

Perimeter dosyalarınızı asla taşımaz, yeniden adlandırmaz veya silmez. Bölgeler yalnızca **Explorer'ın bir simgeyi
nerede çizdiğini** değiştirir. Perimeter kapandığında her simge masaüstüne geri döner. Tepsi menüsündeki **Tüm
masaüstü simgelerini geri yükle** aynı işi istediğiniz an yapar.

## Sorun giderme

| Sorun | Ne yapmalı |
|---|---|
| Çökme veya elektrik kesintisinden sonra masaüstünde simgeler yok | Perimeter'ı yeniden başlatın, ardından tepsi › **Çıkış**. Perimeter olmadan: masaüstüne sağ tıklayın › **Görünüm** › **Simgeleri otomatik düzenle**'yi açın (bu diğer simgelerinizi de yeniden dizer). |
| "Kısayol zaten kullanılıyor" | Ctrl+Alt+Space'i başka bir uygulama kullanıyor. **Ayarlar › Öne getirme**'yi açıp başka bir tuş birleşimine basın. |
| Monitör değişikliğinden sonra bölgeler ekran dışında | Tepsi › **Tüm bölgeleri birincil monitöre taşı** veya tepsi › **Anlık görüntüler…**'den bir yedeği geri yükleyin. |
| Kurulum engelleniyor | [Kurulum](#kurulum) bölümündeki 4. adıma bakın. |

Günlükler: **Ayarlar › Gelişmiş › Günlükler**.

## Sorun bildirme

Lütfen şunları ekleyin:

- Perimeter sürümünüz (**Ayarlar › Gelişmiş**) ve Windows sürümünüz (`winver`);
- ne yaptığınız, ne beklediğiniz ve ne olduğu;
- `%LocalAppData%\Perimeter\logs` klasöründen bugünün günlük dosyası. Günlüklerde masaüstünüzdeki dosya adları
  bulunur; paylaşmak istemediğiniz her şeyi silin.

Perimeter, tek bir geliştiricinin yaptığı beta bir yazılımdır. Denediğiniz için teşekkürler.

---

<sub>Lisans: henüz seçilmedi. Bir lisans yayımlanana kadar kurulum dosyaları yalnızca kişisel deneme amaçlı sunulur.</sub>
