# Buki'nin Ziyafet Yolculuğu

Bukalemun Buki dilini fırlatıp böcek yakalıyor. Oyunda on dünya, 100 bölüm ve her dünyanın sonunda bir boss var. İlk 50 bölüm Gemini Canvas'taki prototipten taşındı; bölüm verisi ve kurallar aynı kaldı, görünüm baştan tasarlandı. 51–100. bölümler sonradan eklendi.

Tek kod tabanı üç yerde çalışıyor:

| Hedef | Nasıl |
| --- | --- |
| Web | Vite + TypeScript + Canvas 2D, çevrimdışı çalışan PWA |
| iOS | Capacitor 9 (Swift Package Manager, CocoaPods gerekmez) |
| Android | Capacitor 9 (Gradle, JDK 21, compileSdk 37) |

## Komutlar

```bash
npm install
npm run dev        # http://localhost:4880 (telefondan aynı ağda da açılır)
npm test           # bölüm verisi ve ilerleme kaydı testleri
npm run build      # tür denetimi + üretim derlemesi (dist/)
npm run preview    # derlenmiş sürümü dene
npx vite build --mode artifact   # barındırılan tek sayfa sürümü (dist-artifact/): PWA yok, fontlar Google Fonts'tan

npm run ios        # derle, iOS'a senkronla, Xcode'u aç
npm run android    # derle, Android'e senkronla, Android Studio'yu aç
npm run cap:sync   # derle ve iki platforma birden kopyala
```

İkonu ya da açılış ekranını değiştirince:

```bash
node scripts/render-icons.mjs   # assets/ ve public/icons/ altını oyunun kendi çizim koduyla üretir
npm run assets                  # iOS ve Android ikon/splash setlerini üretir
```

### Geliştirme bayrakları (yalnız web)

- `?unlockAll`: bütün bölümleri açar (kayda yazılmaz)
- `?level=12`: 12. bölümün tanıtımını açar; `&play` eklenirse doğrudan başlar
- `?debug`: üretim derlemesinde `window.__buki` test kancasını açar
- `?lang=en` / `?lang=tr`: cihaz dilinin yerine bu dili kullanır
- `?fakeAds`: reklam yerine 2 saniyelik bir deneme ekranı ve üstte çizgili bir deneme banner'ı gösterir; reklam akışlarını tarayıcıda denemek için (geliştirme sunucusunda ya da `?debug` ile)

## Proje yapısı

```
src/
  data/levels.ts        10 dünya, 100 bölüm (1–50 prototiple birebir), böcekler, güçlendirmeler, kostümler
  game/engine.ts        oyun döngüsü, dil, çarpışma, boss, Kiko, otomatik mod, his efektleri
  game/art/             kodla çizilen bütün görseller (Buki, böcekler, bosslar, engeller, arka planlar)
  ui/                   harita, oyun ekranı, alt sayfalar (tanıtım, mola, sonuç, dükkân, ayarlar)
  ui/extras.ts          sandıklar, günlük ödül, günün görevi ve sonsuz ziyafet sayfaları
  audio/sound.ts        Web Audio ile üretilen efektler ve dünya müzikleri (dosya yok)
  platform/native.ts    titreşim, kalıcı kayıt, durum çubuğu, Android geri tuşu
  platform/ads.ts       AdMob: izin formu, üst banner, ödüllü video, bölüm arası reklam (web'de reklam yok)
  platform/adsConfig.ts reklam kimlikleri ve sıklık kuralları
  platform/ageGroup.ts  yaş grubu: reklamlar yetişkin mi çocuk ayarlı mı
  platform/adPacing.ts  bölüm arası reklamın ne zaman çıkacağı (saf fonksiyonlar, test edilir)
  platform/leaderboard.ts  skor tablosu (Game Center / Play Games), varsayılan kapalı
  state/progress.ts     ilerleme ve ayarlar (cihazda Preferences, web'de localStorage)
  i18n/index.ts         dil seçimi ve L(tr, en) yardımcısı
tests/                  vitest
scripts/                ikon üretici, çizim QA sayfası
ios/, android/          Capacitor native projeleri
  ios/App/App/GameServicesPlugin.swift                         Game Center eklentisi
  android/app/src/main/java/com/enesgame/buki/GameServicesPlugin.java  Play Games eklentisi
```

## Prototipten farklar

- Bölümler sırayla açılır. Prototipte 50 bölümün hepsi baştan açıktı.
- Gerçek para gibi görünen deneme düğmeleri kaldırıldı (VIP ₺49,99, 500 altın ₺29,99, sahte ödüllü reklam). Altın yalnızca oyunda kazanılıyor. Gerçek satın alma ve reklam için StoreKit, Google Play Billing ve bir reklam SDK'sı ayrıca bağlanmalı.
- Emoji yerine kodla çizilmiş görseller kullanılıyor, çünkü emoji iOS, Android ve Windows'ta farklı görünüyor.
- Dilin ucu artık adım adım taranıyor. Prototipte hızlı dil 24 piksellik tuğlanın içinden geçebiliyordu.
- Oyun alanı HUD'un altından başlıyor. Ekran sarsıntısı, kısa kare dondurma ve titreşim eklendi. Hepsi ayarlardan kapatılabiliyor.
- Tehlike ve engeller ilk göründükleri bölümün tanıtımında "Yeni" kartıyla anlatılıyor.
- Yenmemesi gereken her şey aynı işareti taşıyor: kırmızı dikenli halka ve köşede kırmızı ✗ rozeti.
- Kiko, Buki'den küçük çiziliyor, hep turkuaz kalıyor ve ayağının altında turkuaz bir halka var. Böylece hangisinin oyuncu olduğu karışmıyor.
- Dükkânda ilk dokunuş yalnızca "Al?" diye soruyor; altın ancak ikinci dokunuşta harcanıyor.
- Yeni **Joker** (sol alttaki sihirli değnek), 10 saniye sürüyor:
  - Engeller saydamlaşıyor ve dil içlerinden geçiyor.
  - Ekrandaki tehlikeler patlıyor; o sürede yenileri gelmiyor.
  - Boss kalkanını kaldıramıyor.
  - Fiyat her bölümde baştan başlar ve her alışta yükselir: 1. bedava, 2. 40 altın, 3. 150 altın; sonra sırayla reklam izle → 150 altın → reklam → 150 altın … Reklam yüklenmemişse (ya da web'de reklam yoksa) reklam adımı da 150 altın olur. Fiyatlar `src/data/levels.ts` içinde `jokerPrice`. Robotun eşi gibi çalışıyor; robotun fiyatı değişmedi.
- Robot (otomatik avlanma) artık tehlike yemiyor ve engelin arkasındaki böceğe dil atmıyor.
- Geç bölümlerde böcekler HUD'un altına ya da Buki'nin ağzının altına sallanmıyor; boss her isabette hızlanıyor ama en fazla 1,8 katına kadar.

## Zorluk düzeltmesi (1–50)

1–4. dünyaların 7–9. bölümlerinde (7–9, 17–19, 27–29, 37–39) hedef prototiptekinden %20 düşük. Oyun testinde bu bölümler haksız gelmişti: görünen yenebilir böcek hedefin yalnız 1,35–1,6 katıydı. Şimdi hepsinde 1,6 katın üstünde.

- 7. bölüm bu yüzden 6. bölümden biraz daha az böcek istiyor (17 yerine 15). Dünyanın ortasında bir nefes bölümü oluyor.
- 5. dünyaya dokunulmadı, orada Kiko her bölümde yardım ediyor.
- Diğer bütün değerler prototiple birebir; testler bunu denetliyor.

## 51–100. bölümler

Her yeni dünya tek bir yeni fikir getiriyor. Fikir, dünyanın ilk bölümünde "Yeni" kartıyla anlatılıyor; son dünya hepsini sırayla geri getiriyor.

| Dünya | Bölümler | Yeni fikir | Boss |
| --- | --- | --- | --- |
| 6. Mercan Sahili | 51–60 | **Kabuklu böcek**: ilk vuruş kabuğu kırar, ikincisi yakalar; kabuğu kırılınca hızlanır (35 puan) | Dev Yengeç: bir koşar, bir durur |
| 7. Nilüfer Bataklığı | 61–70 | **Obur kurbağa**: ünlem koyduğu böceği kapar. Önce sen yersen ya da kurbağayı diline çarparsan kaçırır | Kurbağa Kral: zıplayarak kaçar |
| 8. Rüzgârlı Çöl | 71–80 | **Rüzgâr**: "Rüzgâr geliyor" uyarısından 1 sn sonra böcekleri yana savurur | Akbaba: ara ara aşağı dalar, rüzgârda savrulur |
| 9. Işıltılı Mantarlık | 81–90 | **Hayalet güve**: soluklaşınca dil içinden geçer, parlayınca yakalanır (35 puan) | Güve Kraliçesi: kaybolup başka yerde belirir |
| 10. Bulut Sarayı | 91–100 | Dört fikir sırayla geri gelir; Kiko her bölümde yanında | Gölge Bukalemun: kalkan açar, kaybolup belirir |

- Joker yeni fikirlere de işler: kurbağalar uyur, yeni rüzgâr başlamaz, bosslar kaybolamaz.
- Hız 5. dünyanın sonundan daha aşağıdan başlıyor. Zorluğu hızdan çok yeni fikir getiriyor.
- Hedefler `expectedEdible` ile hesaplanıyor: bölümde görünecek yenebilir böcek sayısı ile hedef arasında planlı bir pay kalıyor. Bu pay 1. bölümde geniş, 9. bölümde daha dar. Oyun testinde payı 1,55'in altında kalan bölümler haksız gelmişti, yenilerde pay hep 1,6'nın üstünde. Testler bunu denetliyor.
- Dükkâna üç kostüm eklendi: Nilüfer tacı, Korsan şapkası, Kaşif şapkası.
- 50. bölümü daha önce bitirmiş kayıtlar açılışta 51. bölüme geçiyor.

## Diller

Oyun cihazın diline göre açılır: Türkçe cihazda Türkçe, diğer bütün dillerde İngilizce.

- Dil iOS/Android'de `@capacitor/device` ile cihazdan, web'de tarayıcıdan okunur. Oturum boyunca değişmez.
- Her metin kullanıldığı yerde iki dilde yazılı: `L('Oyna', 'Play')`. Yeni bir metin eklerken ikisini birlikte yazın.
- Bölüm ve dünya adlarının İngilizceleri `src/data/levels.ts` içinde `WORLD_EN` tablosunda.
- iOS izleme izni metni `ios/App/App/en.lproj` ve `tr.lproj` altındaki `InfoPlist.strings` dosyalarında. `Info.plist`'te varsayılan bölge İngilizce.
- Testler Türkçe metinlerle çalışır (`tests/setup.ts`); İngilizce verileri `tests/i18n.test.ts` denetler.

## Kolay mod

Bir bölüm üst üste 4 kez kaybedilirse 5. deneme kolaylaşır. Boss'ta bu 2 kayıptan sonra olur. Kurallar `assistLevel` içinde (`src/data/levels.ts`):

- Hedef dörtte bir azalır.
- 10 saniye fazla süre verilir, böcekler %15 yavaşlar.
- Tehlikeli böcekler yarıya iner.
- Kiko baştan yanındadır, kurbağa bir eksilir, rüzgâr yumuşar.
- Boss'ta daha çok kolaylaşır: gereken isabet %40 azalır, boss %20 yavaş gezer, kalkanını 5 yerine 7 saniyede bir açar.

Kolay mod iki yerde sunulur: "Süre bitti" ekranında ("Kolay modda dene" düğmesi) ve bölüm kartındaki "Kolay mod" anahtarında. Anahtar açık gelir; oyuncu isterse kapatıp normal oynar. Kolay moda bir kayıp kalınca bunu söyleyen bir not çıkar. Bölüm kazanılınca sayaç sıfırlanır.

İlk iki boss'un (10. ve 20. bölüm) canı ayrıca %20 düşük: 16 ve 19 isabet.

- En az 15 saniye oynanıp yarıda bırakılan deneme (baştan başlat ya da haritaya dön) de kayıp sayılır.
- Reklamla devam edilen kayıp geri alınır.

Sayaç kayıtta tutulur (`fails`), uygulama kapanınca da kalır.

## Oyuncuyu geri getirenler

Hepsi haritadaki düğmelerden açılır. "Günlük ödül", "Günün görevi" ve "Sonsuz" düğmeleri 6. bölüm açılınca "Oyna"nın üstünde belirir.

| Özellik | Ne zaman açılır | Ne verir |
| --- | --- | --- |
| Günlük ödül | Her gün ilk açılışta kendiliğinden gelir (2. bölümden sonra) | 7 günlük seri: 20, 30, 40, 50, 60, 80, 120 altın. Gün kaçırılırsa seri baştan başlar. Reklam izlenirse ikiye katlanır |
| Günün görevi | 6. bölümden sonra | Oyuncunun geldiği yerden bir bölüm, günün kuralıyla (ör. "Altın yağmuru"). Aynı gün aynı yerdeki herkese aynı görev. İlk kazanç 60 altın |
| Sonsuz ziyafet | 10. bölüm kazanılınca | 30 saniyeyle başlar, her yakalama süre ekler (en çok 45 sn). 10 yakalamada bir yeni dalga gelir; dalgalar hızlanır ve sırayla dünyaları dolaşır. En iyi skor saklanır; puanın yüzde biri kadar altın verir, en çok 80 |
| Ustalık | Dünyanın boss'u yenilince o dünyanın bölümlerinde | Bölüm kartındaki "Ustalık" anahtarı: böcekler %20 hızlı, hedef %15 yüksek, süre %10 kısa, tehlike daha çok. Kazanınca taç ve 1,5 kat altın. Taçlar haritada ve dünya başlığında görünür |
| Yıldız sandığı | Her 15 yıldızda bir (20 sandık) | 45–140 altın. 5., 10., 15. ve 20. sandıktan bir kostüm çıkar |

Oyunun içinde de iki şey değişti:

- **Renk serisi:** Aynı renkten böcekler art arda yakalanınca her biri ek puan verir. Her 3. yakalamada "Renk şöleni" olur ve süreye 1 saniye eklenir. Seri, HUD'da rengin noktası ve kaçıncı yakalama olduğuyla görünür. Tehlikeli böcek seriyi bozar.
- **Tehlike affı:** Dil yalnız dokunulan noktanın yakınındaki tehlikeli böceği yer (`HAZARD_AIM_SLACK`). Dilin yolundan geçen tehlike artık cezaya yol açmaz.

### Ekonomi

- Bölüm başına altın 11–16'dan başlar, son dünyalarda 60–160'a çıkar (`coinsFor`).
- 100 bölümün tamamı 1–3 yıldızla 4.000–6.300 altın getirir; günlük ödül, sandık ve görevler bunun üstüne eklenir.
- Dükkânda yaklaşık 7.500 altınlık eşya var.
- Önceki formül bir haftalık simülasyonda 5.000–130.000 altın biriktiriyordu ve altının değeri kalmıyordu.
- 25 kostüm var:
  - klasik görünüm;
  - her dünyada 2 kostüm, o dünya açılınca satın alınabilir;
  - 4 kostüm sandıklardan çıkar.

## Reklamlar

Reklamlar yalnız iOS ve Android uygulamasında çalışır (Google AdMob, `@capacitor-community/admob`). Web sürümünde, PWA'da ve paylaşılan bağlantıda reklam yoktur.

| Yer | Tür | Ne olur |
| --- | --- | --- |
| Harita ve menülerin en üstü | Banner (uyarlanabilir) | Çentiğin / durum çubuğunun hemen altında sabit durur. Bölüm oynanırken gizlenir. Reklam yüklenemezse boşluk kapanır, bir dakika sonra yeniden denenir |
| Engel kaldırma jokeri | Ödüllü video | 4., 6., 8. … jokerin bedeli (bkz. joker fiyat sırası) |
| "Süre bitti" ekranı | Ödüllü video | Sonuna kadar izlenirse 15 saniye daha oynanır; her denemede bir kez |
| "Bölüm tamam" ekranı | Ödüllü video | Kazanılan altın ikiye katlanır |
| Dükkân | Ödüllü video | 60 altın; sonraki için 4 dakika bekleme |
| Bölüm arası | Geçiş reklamı | Kurallar aşağıda |

Bölüm arası reklamın kuralları (`AD_POLICY`, `src/platform/adPacing.ts`):

- 15. bölüm açılmadan hiç çıkmaz.
- Oturumun ilk 10 dakikasında çıkmaz. Uygulama 30 dakikadan uzun arka planda kalıp geri gelirse yeni oturum başlar.
- Herhangi bir tam ekran reklamdan (ödüllü dahil) 5 dakika geçmeden çıkmaz.
- İki bölüm arası reklam arasında en az 4 bölüm biter.
- Kayıptan sonra çıkmaz. Üst üste 2 ya da daha çok kaybı bitiren galibiyetten sonra da çıkmaz.

Simülasyonda ödüllü video izlemeyen en hızlı oyuncu eski kurallarla saatte yaklaşık 15 bu reklamı görüyordu. Yeni kurallarla en çok 8 görüyor; çoğu oyuncu 0–1 görüyor.

- Ödüllü videolar oyuncu düğmeye basınca oynar. Video yarıda kapanırsa ödül verilmez.
- Reklam açıkken oyunun sesi kısılır.
- Banner ile üst çubuk arasında 8 px boşluk var (`AD_POLICY.bannerGapPx`), duraklat düğmesine basarken reklama yanlışlıkla dokunulmasın diye. Banner'ı kapatmak için `AD_POLICY.banner: false`.

Açılışta Google'ın izin formu (UMP; AB/İngiltere'de görünür) ve iOS'ta izleme izni sorulur. Ayarlar'da gerekirse "Reklam gizlilik seçenekleri" düğmesi çıkar.

### Gerçek reklama geçiş

Android'de gerçek kimlikler takılı (2026-12-22), iOS'ta hâlâ Google'ın **deneme kimlikleri** var. Bütün derlemeler deneme reklamı gösterir; gerçek reklam yalnız `npm run android:release` ile çıkan Play sürümünde açılır (`VITE_REAL_ADS=1`). `site/app-ads.txt` geliştirici sitesinin kök dizinine yüklenir. Adımlar:

1. [AdMob](https://admob.google.com)'da hesap açın, ödeme bilgilerini girin.
2. iOS ve Android için birer uygulama ekleyin, her birine bir "Ödüllü", bir "Geçiş" ve bir "Banner" reklam birimi oluşturun.
3. Reklam birimi kimliklerini `src/platform/adsConfig.ts` içine yazın; yayın derlemesini `VITE_REAL_ADS=1` ile alın.
4. Uygulama kimliklerini (içinde `~` olan) yazın:
   - Android: `android/app/src/main/res/values/strings.xml` içinde `admob_app_id`
   - iOS: `ios/App/App/Info.plist` içinde `GADApplicationIdentifier`
5. `Info.plist`'teki `SKAdNetworkItems` listesine Google'ın [iOS kurulum sayfasındaki](https://developers.google.com/admob/ios/quick-start#update_your_infoplist) diğer kimlikleri ekleyin. Şu an yalnız Google'ın kendi kimliği var.
6. AdMob'da "Privacy & messaging" altında GDPR mesajını oluşturun; izin formu ancak o zaman çıkar.
7. Mağazaya göndermeden önce kendi cihazınızı test cihazı olarak ekleyin. Kendi reklamınıza tıklamak hesabı kapattırabilir.
8. `npm run cap:sync` ile native projeleri güncelleyin.

### Yaşa göre reklam

Oyun her yaş için; hedef kitlede çocuklar da var. Uygulama ilk açılışta doğum yılını nötr biçimde sorar (`ui/ageSheet.ts`) ve cevap gelmeden reklam isteği göndermez. Cihazda yalnız yaş grubu saklanır, doğum yılı saklanmaz (`platform/ageGroup.ts`).

- **18 yaş ve üstü:** normal reklam. Gereken yerde izin formu, iOS'ta izleme izni sorulur.
- **18 yaş altı:** çocuk ayarlı, kişiselleştirilmemiş reklam. İzleme izni sorulmaz. Yalnız yıl bilindiği için 18'ini o yıl dolduranlar da bu gruptadır.

Mağaza tarafı:
- **Google Play:** Hedef kitlede çocuk yaş gruplarını da büyükleri de işaretleyin; Families politikası geçerlidir.
- **App Store:** "Kids" kategorisine girmeyin; orada üçüncü taraf reklam büyük ölçüde yasak.

### Gizlilik politikası

Sayfa `site/buki/privacy.html` (TR + EN); uygulamaya paketlenmez, ayrı yayımlanır. Yayımlayınca adresini `adsConfig.ts` içinde `PRIVACY_URL`'ye yazın, Ayarlar'da bağlantısı çıkar. Skor tablosu açılırsa ya da yeni bir SDK eklenirse sayfayı güncelleyin.

## Play sürümü (AAB)

1. Bir kez: `npm run android:key`. Yükleme anahtarı ve rastgele şifresi `~/buki-anahtar/` klasörüne yazılır. Klasörü yedekleyin, hiçbir depoya koymayın.
2. Her yüklemeden önce `android/app/build.gradle` içinde `versionCode`'u bir artırın (ilk yükleme 1).
3. `npm run android:release`: testleri çalıştırır, gerçek reklamlı imzalı paketi masaüstüne `Buki-<sürüm>-<kod>.aab` olarak koyar.

## Skor tablosu

Sonsuz ziyafetin en iyi skoru Game Center'a (iOS) ve Google Play Games'e (Android) gönderilebilir. Tablo varsa sonuç ekranında ve sonsuz ziyafet sayfasında "Sıralama" düğmesi çıkar. Mağaza tarafı kurulana kadar kapalıdır (`LEADERBOARD.enabled: false`, `src/platform/leaderboard.ts`). Kapalıyken iki eklenti de hiç çalışmaz.

Açmak için:

1. **iOS**
   - App Store Connect'te uygulamaya bir skor tablosu ekleyin: "Classic", sıralama "High to Low". Kimliği `LEADERBOARD.ios` ile aynı olsun (şu an `buki.endless.best`).
   - Xcode'da App hedefinin Signing & Capabilities sekmesine "Game Center" ekleyin.
2. **Android**
   - Play Console'da uygulama için Play Games Services kurun ve bir skor tablosu ekleyin.
   - Skor tablosunun kimliğini `LEADERBOARD.android` içine yazın.
   - Proje kimliğini (sayı) `android/app/src/main/res/values/strings.xml` içinde `game_services_project_id` alanına yazın.
   - SDK'nın açılışta kendi kendine başlamasını sağlayan sağlayıcı `AndroidManifest.xml`'de kaldırıldı; eklenti SDK'yı ilk çağrıda başlatır. Bunu değiştirmeyin.
3. `LEADERBOARD.enabled: true` yapın ve `npm run cap:sync` çalıştırın.

## Mağazaya çıkmadan önce

- Paket kimliği şu an `com.enesgame.buki` (`capacitor.config.ts`). Mağazaya çıkmadan önce kalıcı olanı seçin.
- iOS: Xcode'da Signing & Capabilities altında Team seçilmeli.
- Android: imzalama anahtarı oluşturulmalı (`android/app` için keystore).
- Gizlilik: Oyunun kendisi veri toplamıyor, ama AdMob reklam için cihaz kimliği, yaklaşık konum ve kullanım verisi topluyor. Bu yüzden:
  - bir gizlilik politikası sayfası gerekir (mağazalar bağlantı ister);
  - App Store'da "App Privacy" bölümü ve Google Play'de "Data safety" formu AdMob'un topladıklarına göre doldurulmalı;
  - Google Play'de "Reklam içerir" işaretlenmeli.
