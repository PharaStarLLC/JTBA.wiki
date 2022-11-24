#### Adding default Error Handler

The error event runs if there is an error on making requests in polling or webhooks

```java
import tech.digitaldojo.jtba.TelegramBot;
import tech.digitaldojo.jtba.events.TelegramEvents;

class Showcase {

    private TelegramBot bot;

    private void anything() {
        bot.on(TelegramEvents.error, System.out::println);
    }

}
```

---

#### Adding Default ReadyHandler

This event runs if the bot is able to make API requests.

```java
import tech.digitaldojo.jtba.TelegramBot;
import tech.digitaldojo.jtba.events.TelegramEvents;

class Showcase {

    private TelegramBot bot;

    private void anything() {
        bot.on(TelegramEvents.ready, (user) -> {
            System.out.println("Bot Ready: " + user);
        });
    }

}
```

---

#### Adding Default TextMessageHandler

The text event runs if the message has any text set to the message object

```java
import tech.digitaldojo.jtba.TelegramBot;
import tech.digitaldojo.jtba.events.MessageEvents;

class Showcase {

    private TelegramBot bot;

    private void anything() {
        bot.on(MessageEvents.text, (message) -> {
            System.out.println("Received Text: " + user);

            String txt = message.text;
            if (txt.startsWith("-echo ")) {
                txt = txt.replaceFirst("-echo ", "");
                message.chat.send(txt);
                message.replyMarkdown("```txt\n" + txt + "\n```");
            }
        });
    }

}
```

---
