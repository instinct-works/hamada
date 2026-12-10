# طيّار

لعبة صغيرة على أندرويد: الكاميرا شغالة وراك زي فلتر، وانت بتطير، والتحكم بصوتك — أي صوت عالي يخليك تطير.

- **أوفلاين بالكامل:** الأبلكيشن مفيهوش صلاحية الإنترنت خالص.
- **المايك هو التحكم:** بيعمل معايرة لصوت الأوضة الأول، وبعد كده الصوت العالي يخليك تطير.
- **الكاميرا اختيارية:** لو رفضتها، اللعبة بتشتغل على خلفية عادية.
- **الرسم أصلي:** كل الرسومات معمولة مخصوص للتطبيق.
- أندرويد 6.0 (minSdk 23) وأحدث.

## التحميل

الـ APK من صفحة الإصدارات: https://github.com/instinct-works/tayyar/releases

## البناء

```bash
# محتاج JDK 17 و build-tools 34.0.0 و platform android-34
VERSION_CODE=1 VERSION_NAME=1.0 ./build.sh
```

## English

Tayyar (طيّار) is a small Android game. The phone camera runs behind the game like a filter, and you fly by speaking: the mic calibrates to the room first, then a loud voice makes you flap.

- Fully offline: the app has no internet permission.
- The mic is the controller.
- Camera is optional; the game runs on a plain background without it.
- All art is original and drawn for this app.
- Android 6.0+ (minSdk 23).

Download the APK from the Releases page. Build with `build.sh` (JDK 17, build-tools 34.0.0, platform android-34); signing takes the keystore path and password from the environment.

## License

GPL-3.0. See [LICENSE](LICENSE).
