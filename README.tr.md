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
  <img src="docs/images/zones-overview.png" alt="Masaüstünde beş Perimeter bölgesi: Programs, Documents ve Archives sekmeli Files, Pictures, toplanmış Folders ve Media" width="100%">
</p>

<p align="center">
  <a href="../../releases/latest"><b>Son sürümü indir</b></a> ·
  <a href="CHANGELOG.md">Yenilikler</a> ·
  <a href="README.md">English</a>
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

### Masaüstünde yaşayan bölgeler

Bölge, masaüstü katmanında, tüm pencerelerin arkasında çizilen yarı saydam ve boyutlandırılabilir bir alandır.
Simgeleri içine sürükleyin; Explorer'ın yeniden başlaması, yeniden başlatma, uyku ve monitör ya da çözünürlük
değişikliklerinden sonra da orada kalırlar.

- Bölgeleri taşıyın, boyutlandırın, yeniden adlandırın; yeniden adlandırmak için başlığa çift tıklayın.
- **Sekmeler:** bir bölgeyi *Belgeler* ve *Arşivler* gibi birkaç sayfaya bölün.
- **Toplama:** bölgeyi başlık çubuğuna kadar toplayın, bir tıkla yeniden açın.
- Bölgedeki simgeleri ada, türe, tarihe veya boyuta göre sıralayın ya da elle dizin.

### Klasör pencereleri

<img src="docs/images/folder-window-details.png" alt="Ayrıntılar görünümünde ad, tarih, tür ve boyut sütunlarıyla bir Projects klasörünü gösteren klasör penceresi" width="100%">

Klasör penceresi herhangi bir klasörü (yerel, OneDrive veya ağ paylaşımı) masaüstünde canlı gösterir. Yeni ve
silinen dosyalar hemen görünür. Simge, liste veya ayrıntılar görünümünü seçin, istediğiniz sütuna göre sıralayın ve
`*.pdf;*.zip` gibi kalıplarla filtreleyin. Explorer'daki gibi açın, dışarı sürükleyin, yeniden adlandırın veya
Windows'un sağ tık menüsünü kullanın.

### Her bölgeyi kendinize göre ayarlayın

<img src="docs/images/appearance-editor.png" alt="Programs bölgesi için arka plan rengi, saydamlık, köşe yuvarlaklığı, simge boyutu, simge tonu ve canlı önizleme içeren Görünüm penceresi" width="100%">

Her bölgenin kendi rengi, saydamlığı, köşe yuvarlaklığı, simge boyutu, simge tonu ve başlık stili vardır; siz
değiştirirken önizleme canlı güncellenir. **Tüm bölgelere uygula…** görünümü bütün bölgelere kopyalar,
**Varsayılan yap** yeni bölgelerde kullanır.

### Soluk simgeler ve duvar kağıdı rengi

<img src="docs/images/fade-and-wallpaper.png" alt="Yan yana üç bölge: normal bir bölge, simgeleri soluk bir bölge ve rengini arkasındaki duvar kağıdından alan bir bölge" width="100%">

- **Simgeleri soldur:** işaretçi bölgenin üzerine gelene kadar simgeler soluk durur; kalabalık bir masaüstü sakin
  görünür.
- **Rengi duvar kâğıdına uydur:** bölge rengini arkasındaki duvar kağıdından alır ve duvar kağıdı değişince
  güncellenir.

İkisi de bölgenin **⋯** menüsünde ve Görünüm penceresinde bulunur.

### Sıralama kuralları

<img src="docs/images/rules-preview.png" alt="Masaüstü öğelerini, her birinin gideceği bölgeyi ve eşleşen kuralı listeleyen Değişiklikleri önizle penceresi" width="100%">

Yeni masaüstü öğeleri uzantı, ad, kısayol hedefi, tarih veya boyuta göre kendiliğinden doğru bölgeye gider.
**Türe göre düzenle…** uygun bölgeleri tek adımda kurar. Bir şey taşınmadan önce Perimeter hangi öğelerin bölgelere
konacağını seçebileceğiniz bir önizleme gösterir ve geri alabilmeniz için önce bir anlık görüntü alır.

### Hızlı gizleme ve öne getirme

<img src="docs/images/overlay.png" alt="Karartılmış bir uygulama penceresinin üstünde gösterilen bölgeler" width="100%">

- **Hızlı gizleme:** masaüstünde boş bir yere çift tıklayınca tüm bölgeler ve simgeler gizlenir; yeniden çift
  tıklayınca geri gelir.
- **Öne getirme:** **Ctrl+Alt+Space** ile bölgeleriniz tüm pencerelerin üstüne gelir; ihtiyacınız olanı açın ve
  hemen işinize dönün.

### Ayarlar

<img src="docs/images/settings.png" alt="Genel sayfası açık Ayarlar penceresi" width="100%">

Tek pencerede Genel (dil, Windows ile başlat), Bölgeler, Kurallar, Öne getirme, Hızlı gizleme ve
Gelişmiş (güncellemeler, günlükler) sayfaları.

- **Anlık görüntüler, dışa ve içe aktarma** (tepsi › Anlık görüntüler…): otomatik düzen yedekleri ve başka bir
  bilgisayara taşıyabileceğiniz düzenler.
- **Türkçe ve İngilizce**, yeniden başlatmadan değiştirilebilir.
- **Kaynak dostu:** boştayken yaklaşık %0 işlemci ve on bölgeyle 100 MB'ın altında bellek.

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
