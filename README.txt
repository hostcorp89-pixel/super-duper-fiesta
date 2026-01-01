WebView приложение для сайта https://my.ig26.ru

Этот проект представляет собой Android-приложение с WebView для отображения сайта https://my.ig26.ru.

Файлы проекта:
- MainActivity.java: основной класс приложения, который загружает веб-сайт в WebView
- AndroidManifest.xml: манифест приложения
- activity_main.xml: макет с WebView
- strings.xml: строковые ресурсы
- build.gradle (в корне и в app/): файлы сборки проекта
- settings.gradle: настройки проекта
- gradle.properties: свойства Gradle

Для сборки APK:
1. Установите Android Studio
2. Импортируйте проект в Android Studio
3. Нажмите Build > Build Bundle(s) / APK(s) > Build APK

Или используйте командную строку:
./gradlew assembleDebug

Сгенерированный APK будет находиться в app/build/outputs/apk/debug/app-debug.apk