СЕГОДНИК — Android-проект (офлайн)

Что внутри:
- приложение Android на WebView;
- расписание и интерфейс лежат внутри APK в app/src/main/assets/index.html;
- интернет для работы не требуется;
- расписание хранится локально на устройстве.

Как собрать APK:
1. Установи Android Studio на компьютер.
2. Открой в Android Studio папку SegodnikAndroid (распакуй ZIP).
3. Дождись Gradle Sync. Нужны Android SDK Platform 35 и JDK 17.
4. Build -> Build Bundle(s) / APK(s) -> Build APK(s).
5. APK появится в app/build/outputs/apk/debug/app-debug.apk.
6. Перенеси APK на телефон Samsung и установи его. Android может попросить разрешить установку из этого источника.

Примечание:
Это исходный Android-проект, а не уже собранный APK. В текущей среде нет Android SDK и Gradle,
поэтому скомпилировать и проверить APK здесь нельзя. Сам HTML уже включён в проект.


СБОРКА ЧЕРЕЗ GITHUB ACTIONS (без установки Android Studio на телефон):
1. Распакуй архив на компьютере.
2. Создай репозиторий на GitHub и загрузи в него всё содержимое папки SegodnikAndroid.
3. Открой вкладку Actions. Если GitHub попросит — разреши запуск workflows.
4. Запусти workflow "Build Android APK" кнопкой Run workflow.
5. После успешной сборки открой запуск workflow и скачай artifact "segodnik-apk".
6. Внутри будет app-debug.apk — перенеси его на телефон и установи.

Важно: для загрузки проекта на GitHub нужен компьютер и аккаунт GitHub. Я не могу сам войти в твой аккаунт или загрузить файлы туда.
