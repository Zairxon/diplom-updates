# diplom-updates

Обновления для генератора дипломов (`diplom.html`).

Приложение для телефона: https://zairxon.github.io/diplom-updates/ (кнопка «Установить приложение»).

Выпуск новой версии:
1. Повысить `APP_VERSION` в `diplom.html` и `CACHE` в `sw.js`, скопировать `diplom.html` в `index.html`.
2. Загрузить файл в релиз `latest`: `gh release upload latest diplom.html --clobber -R Zairxon/diplom-updates`.
3. Поменять `version` в `version.json` и запушить.
