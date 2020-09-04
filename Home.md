VK SDK for Golang готовая реализация основных функций VK API для языка Go.

- [PkgGoDoc](https://pkg.go.dev/github.com/SevereCloud/vksdk?tab=subdirectories)
- [Чат](https://vk.me/join/AJQ1d6Or8Q00Y_CSOESfbqGt)

## Возможности

- [API](https://github.com/SevereCloud/vksdk/tree/master/api#api)
  - Возвращает готовые структуры
  - Реализовано 400+ методов
  - Возможность изменять обработчик запросов
  - Возможность изменять HTTP клиент
  - Ограничитель запросов
  - Загрузка файлов
- [Callback API](https://github.com/SevereCloud/vksdk/tree/master/callback#callback-api)
  - Поддерживает все события
  - Возвращает готовые структуры
- [Bots Long Poll API](https://github.com/SevereCloud/vksdk/tree/master/longpoll-bot#bots-long-poll-api)
  - Поддерживает все события
  - Возвращает готовые структуры
  - Возможность изменять HTTP клиент
- [User Long Poll API](https://github.com/SevereCloud/vksdk/tree/master/longpoll-user#user-long-poll-api)
  - Возвращает готовые структуры
  - Возможность изменять HTTP клиент
- [Streaming API](https://pkg.go.dev/github.com/SevereCloud/vksdk/streaming)
  - Возвращает готовые структуры
  - Возможность изменять HTTP клиент
- [FOAF](https://github.com/SevereCloud/vksdk/tree/master/foaf#foaf)
  - Работает с пользователями и группами
  - Возвращает готовые структуры
- [VK Mini Apps](https://github.com/SevereCloud/vksdk/tree/master/vkapps#vk-mini-apps)
  - Проверка параметров запуска
  - Промежуточный http обработчик
- [Payments API](https://pkg.go.dev/github.com/SevereCloud/vksdk/payments)
  - Обрабатывает уведомления о платежах
- [Скиллы Маруси](https://pkg.go.dev/github.com/SevereCloud/vksdk/marusia)
  - Готовые структуры и методы
  - Обработка запросов от Маруси

## Установка

```shell
# go mod init mymodulename
go get github.com/SevereCloud/vksdk@latest
```

## Примеры использования

- [Joe](https://github.com/go-joe/joe) адаптер: <https://github.com/tdakkota/joe-vk-adapter>
- [Logrus](https://github.com/sirupsen/logrus) hook: <https://github.com/SevereCloud/vkrus>

### Пример

```go
package main

import (
	"log"

	"github.com/SevereCloud/vksdk/api"
	"github.com/SevereCloud/vksdk/api/params"
	"github.com/SevereCloud/vksdk/longpoll-bot"
	"github.com/SevereCloud/vksdk/object"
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
	lp, err := longpoll.NewLongpoll(vk, group[0].ID)
	if err != nil {
		log.Fatal(err)
	}

	// Событие нового сообщения
	lp.MessageNew(func(obj object.MessageNewObject, groupID int) {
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