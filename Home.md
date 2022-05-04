VK SDK for Golang готовая реализация основных функций VK API для языка Go.

Данная библиотека поддерживает версию API **5.131**.

- [PkgGoDoc](https://pkg.go.dev/github.com/SevereCloud/vksdk/v2?tab=subdirectories)
- [Чат](https://vk.me/join/AJQ1d6Or8Q00Y_CSOESfbqGt)
- [Миграция до v2](https://github.com/SevereCloud/vksdk/wiki/%D0%9C%D0%B8%D0%B3%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D0%B4%D0%BE-v2)

## Возможности

- [API](https://github.com/SevereCloud/vksdk/wiki/API)
  - Возвращает готовые структуры
  - Реализовано 400+ методов
  - Возможность изменять обработчик запросов
  - Возможность изменять HTTP клиент
  - Ограничитель запросов
  - Загрузка файлов
- [Callback API](https://github.com/SevereCloud/vksdk/wiki/Callback)
  - Поддерживает все события
  - Возвращает готовые структуры
- [Bots Long Poll API](https://github.com/SevereCloud/vksdk/blob/master/longpoll-bot/README.md)
  - Поддерживает все события
  - Возвращает готовые структуры
  - Возможность изменять HTTP клиент
- [User Long Poll API](https://github.com/SevereCloud/vksdk/wiki/User-Long-Poll-API)
  - Возвращает готовые структуры
  - Возможность изменять HTTP клиент
- [Streaming API](https://pkg.go.dev/github.com/SevereCloud/vksdk/streaming)
  - Возвращает готовые структуры
  - Возможность изменять HTTP клиент
- [FOAF](https://github.com/SevereCloud/vksdk/wiki/FOAF)
  - Работает с пользователями и группами
  - Возвращает готовые структуры
- [VK Mini Apps](https://github.com/SevereCloud/vksdk/wiki/VK-Mini-Apps)
  - Проверка параметров запуска
  - Промежуточный http обработчик
- [Payments API](https://pkg.go.dev/github.com/SevereCloud/vksdk/v2/payments)
  - Обрабатывает уведомления о платежах
- [Скиллы Маруси](https://pkg.go.dev/github.com/SevereCloud/vksdk/v2/marusia)
  - Готовые структуры и методы
  - Обработка запросов от Маруси

## Установка

```shell
# go mod init mymodulename
go get github.com/SevereCloud/vksdk/v2@latest
```

## Примеры использования

- [Joe](https://github.com/go-joe/joe) адаптер: <https://github.com/tdakkota/joe-vk-adapter>
- [Logrus](https://github.com/sirupsen/logrus) hook: <https://github.com/SevereCloud/vkrus>

### Пример

```go
package main

import (
	"context"
	"log"

	"github.com/SevereCloud/vksdk/v2/api"
	"github.com/SevereCloud/vksdk/v2/api/params"
	"github.com/SevereCloud/vksdk/v2/longpoll-bot"
	"github.com/SevereCloud/vksdk/v2/events"
)

func main() {
	token := "<TOKEN>" // рекомендуется использовать os.Getenv("TOKEN")
	vk := api.NewVK(token)

	// Получаем информацию о группе
	group, err := vk.GroupsGetByID(api.Params{})
	if err != nil {
		log.Fatal(err)
	}

	// Инициализируем longpoll
	lp, err := longpoll.NewLongPoll(vk, group[0].ID)
	if err != nil {
		log.Fatal(err)
	}

	// Событие нового сообщения
	lp.MessageNew(func(_ context.Context, obj events.MessageNewObject) {
		log.Printf("%d: %s", obj.Message.PeerID, obj.Message.Text)

		if obj.Message.Text == "ping" {
			b := params.NewMessagesSendBuilder()
			b.Message("pong")
			b.RandomID(0)
			b.PeerID(obj.Message.PeerID)

			_, err := vk.MessagesSend(b.Params)
			if err != nil {
				log.Fatal(err)
			}
		}
	})

	// Запускаем Bots Longpoll
	log.Println("Start longpoll")
	if err := lp.Run(); err != nil {
		log.Fatal(err)
	}
}
```