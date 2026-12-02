# Консоль GREEN-API

Тестовое задание на должность специалиста технической поддержки 2 линии. Страница на HTML, CSS и JavaScript открывается в браузере без сборки и установки зависимостей.

[Открыть консоль](https://romchikpp5373-sudo.github.io/green-api-support-test/) · [Видео с демонстрационными ответами](https://romchikpp5373-sudo.github.io/green-api-support-test/demo.mp4)

## Как проверить

1. Создайте тестовый инстанс в [личном кабинете GREEN-API](https://console.green-api.com/) и подключите WhatsApp по QR-коду.
2. Откройте страницу проекта или локальный `index.html`. Введите `idInstance` и `apiTokenInstance`. Если в кабинете указан отдельный `apiUrl`, укажите его в разделе «Хост API».
3. Нажмите `getSettings` и `getStateInstance`. При подключённом WhatsApp второй метод возвращает `"stateInstance": "authorized"`.
4. Для `sendMessage` введите номер получателя с кодом страны и текст. Для `sendFileByUrl` введите номер и прямую публичную ссылку на файл. Если расширение отсутствует в пути ссылки, укажите имя с расширением в разделе «Имя файла».
5. Проверьте HTTP-статус и тело ответа справа. `idMessage` означает, что GREEN-API принял сообщение в очередь. Фактическую доставку проверьте в WhatsApp.

Запросы выполняются из браузера напрямую на HTTPS-хост GREEN-API. Токен вводится в скрытое поле и программно не сохраняется. Ответ можно выделить и скопировать.

## Методы

- [getSettings](https://green-api.com/docs/api/account/GetSettings/) — настройки инстанса.
- [getStateInstance](https://green-api.com/docs/api/account/GetStateInstance/) — состояние инстанса.
- [sendMessage](https://green-api.com/docs/api/sending/SendMessage/) — постановка текстового сообщения в очередь.
- [sendFileByUrl](https://green-api.com/docs/api/sending/SendFileByUrl/) — постановка файла по URL в очередь.
