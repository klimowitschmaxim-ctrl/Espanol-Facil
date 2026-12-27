КАК ПОЛУЧИТЬ APK ЧЕРЕЗ GITHUB ACTIONS

1) На GitHub нажми + (вверху) -> New repository.
2) Назови репозиторий EspanolFacil, выбери Public или Private, нажми Create repository.
3) На странице нового репозитория нажми Add file -> Upload files.
4) Распакуй этот ZIP на телефоне/компьютере и загрузи ВСЕ содержимое папки EspanolFacil_GitHub в корень репозитория (включая папку .github). Не загружай сам ZIP.
5) Нажми Commit changes.
6) Открой вкладку Actions. Workflow Build Español Fácil APK запустится.
7) Открой завершённый запуск workflow. Внизу секции Artifacts нажми EspanolFacil-debug-apk — скачай ZIP артефакта.
8) Распакуй скачанный ZIP. Внутри app-debug.apk. Перешли APK на телефон и установи (Android может попросить разрешить установку из этого источника).

Если вкладка Actions просит разрешение — разреши workflows. В репозитории файл .github/workflows/build-apk.yml должен присутствовать.
