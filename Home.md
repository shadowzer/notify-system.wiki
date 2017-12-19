# Подготовка
Перед запуском необходимо
1. Установить RabbitMQ и запустить его. [Инструкция](https://www.rabbitmq.com/download.html)
2. Создать бота в нужном сервисе. \
[Создать бота в Telegram](https://core.telegram.org/bots/#3-how-do-i-create-a-bot) \
[Создать бота в Viber](https://developers.viber.com/docs/general/get-started/#get-started-with-bots)
3. Добавить в файлы конфигурации токены авторизации и URL к API нужных сервисов: \
`TelegramBaseUrl`, `TelegramAuthToken`, `ViberBaseUrl`, `ViberAuthToken`
4. Добавить в файлы конфигурации URL к RabbitMQ: `RabbitMQUrl`
5. Добавить в файлы конфигурации URL, на который нужно пересылать сообщения от пользователей: `BankWebhookUrl`
6. Для получения сообщений от пользователей мессенджеров необходимо иметь доверенный сертификат от центра сертификации.
\
\
Далее необходимо развернуть Gateway, BankGateway и в зависимости от сервиса соответствующий Handler и Webhook.

# Gateway
Gateway - консольное приложение, которое выполняет роль внешнего шлюза приложения. Gateway отправляет готовые сообщения к API нужного сервиса.
## Использование
Запускаем консольное приложение Gateway.exe
  
# Bank Gateway
Bank Gateway - ASP.NET Web API приложение, являющееся RESTful сервисом. Сервис принимает запросы от банка и передает сообщения от пользователей банку.
## Использование
Деплоим приложение на IIS сервер и запускаем его. SSL сертификат для этого приложения не обязателен. \
Отправляем HTTP POST запрос с JSON телом на URL <bank.gateway.url:port>/sendMessage \
На данный момент поддерживаются сервисы: Telegram, Viber. \
Примеры запросов:

	{
	  "Service": "Telegram",
	  "Message": {
	    "Id": "123456789",
	    "Text": "Hello to telegram user with chat_id = 123456789"
	  }
	}

	{
	  "Service": "Viber",
	  "Message": {
	    "Id": "123456789",
	    "Text": "Hello to viber receiver = 123456789"
	  }
	}

# Telegram Handler
TelegramHandler - консольное приложение, которое занимается преобразованием сообщений API банка к Telegram API и наоборот.
## Использование
Запускаем консольное приложение TelegramHandler.exe

# Telegram Webhook
Telegram Webhook - ASP.NET Web API приложение. При получении нового сообщения от пользователя Telegram бот пересылает сообщение на этот сервис.
## Использование
Деплоим приложение на IIS сервер. В настройках указываем 1 из портов (Telegram поддерживает только эти порты для webhook): `443, 80, 88, 8443`. \
Далее обязательно выставляем протокол **HTTPS** и выбираем **доверенный валидный SSL сертификат**. Без этого Telegram попросту не будет пересылать сообщения на сервис. \
После подготовки webhook'а сообщаем о нем нашему Telegram боту. [Полная инструкция](https://core.telegram.org/bots/api#setwebhook). \
Посылаем HTTP POST запрос по адресу: `https://api.telegram.org/bot<token>/setWebhook`, где \<token\> - токен авторизации Telegram, \<telegram.webhook.url:port\> - URL к вашему IIS серверу с webhook'ом с указанием порта.

	{
	  "url": "https://<telegram.webhook.url:port>/getUpdate"
	}

[Получить информацию о текущем webhook'е](https://core.telegram.org/bots/api#getwebhookinfo) \
[Удалить текущий webhook](https://core.telegram.org/bots/api#deletewebhook)

# Viber Handler
// описание
## Использование
// инструкция

# Viber Webhook
// описание
## Использование
// инструкция