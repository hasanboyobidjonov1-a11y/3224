# Kalkulyator Android ilovasi

Ushbu loyiha HTML/CSS/JavaScript kalkulyatorini Capacitor yordamida Android APK ga yig'adi.

## GitHub orqali APK olish

1. ZIP faylni kompyuteringizga oching.
2. Ichidagi barcha fayl va papkalarni GitHub'dagi yangi repository'ga yuklang.
3. Repository nomi masalan: `kalkulyator-apk`.
4. `Actions` bo'limiga kiring.
5. `Android APK yaratish` workflow ishga tushishini kuting. Yoki `Run workflow` tugmasini bosing.
6. Jarayon yashil belgi bilan tugagach, shu workflow sahifasining pastidagi **Artifacts** bo'limidan `Kalkulyator-APK` faylini yuklab oling.
7. ZIP ichidagi `app-debug.apk` faylini Android telefoningizga o'tkazib o'rnating.

## Muhim

- Bu `debug APK`; sinov va shaxsiy foydalanish uchun.
- Play Marketga joylash uchun alohida release build va imzolash kaliti kerak.
- APK yaratish GitHub Actions orqali avtomatik bajariladi; kompyuterda Android Studio o'rnatish shart emas.
