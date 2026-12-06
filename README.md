# Kapak Açık

Açtığın gıda ve kozmetik ürünlerini kaydet. Açılış gününü seç ve üreticinin açıldıktan sonrası için belirttiği süreyi gün, hafta veya ay olarak gir. Bitiş tarihi takvimde hesaplanır. Bir ürünün takibini bitirince kayıt arşive geçer. **Yeniden açtım** önceki bilgileri yeni bir forma taşır. Kaydetmeden önce ambalajdaki süreyi kontrol edebilirsin.

Ambalajdaki son kullanma tarihi, saklama koşulları ve üreticinin talimatları geçerlidir. Hesaplanan takip tarihi, ürünün güvenli veya kullanılabilir olduğunu belirlemez.

Listeyi tarihe ve kayıt türüne göre filtreleyebilirsin. Arşivlemeden hemen sonra **Geri al** düğmesi görünür.

## Web

Node.js 20 veya üstüyle `npm run dev` çalıştır ve [yerel uygulamayı](http://127.0.0.1:4182/) aç. Kurulum gerektiren JavaScript bağımlılığı yoktur. Statik yayın için `index.html`, `styles.css`, `app.js`, `config.js`, `dates.js`, `records.js` ve `assets/` yeterlidir.

## Android

Android 8.0 veya üstü. APK internetsiz çalışır. **Bildirimleri aç** ile Android bildirim iznini ver. Uygulama, takip bitişinin olduğu gün yerel saatle 09.00 civarında hatırlatır. Bildirimden bir saat veya ertesi gün 09.00’a erteleyebilirsin. Android pil yönetimi bildirimi geciktirebilir.

Tarayıcı ve APK kayıtları cihazda saklar. **Yedek** menüsünden JSON dosyası oluşturup aynı uygulamanın web veya Android sürümüne aktarabilirsin. İçe aktarma yeni kayıtları ekler ve aynı kimlikli mevcut kayıtları korur. Tarayıcı sürümü arka planda sistem bildirimi göndermez.

### Derleme ve test

- Web testi: `npm test`
- Android: JDK 17+, Android SDK Platform 36 ve `ANDROID_HOME` gerekir. Android Studio’da `android/` klasörünü aç veya bu klasörde Windows’ta `gradlew.bat :app:assembleDebug` çalıştır.
- Otomatik Android akış testi için ayrıca `:app:assembleDebugAndroidTest` derle. İki APK’yı emülatöre kur ve Android 13 ve üstünde `adb shell pm grant app.kapakacik.debug android.permission.POST_NOTIFICATIONS` çalıştır. Ardından `adb shell am instrument -w app.kapakacik.debug.test/app.kapakacik.SmokeInstrumentation` komutunu çalıştır.

Newsreader, [SIL Open Font License](assets/fonts/OFL.txt) ile dağıtılır.
