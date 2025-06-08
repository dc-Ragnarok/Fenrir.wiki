<p align="center">
    <img src="https://raw.githubusercontent.com/dc-Ragnarok/Fenrir/master/assets/logo.svg" height="150px">
</p>

Fenrir, a PHP library for interacting with both Discord's Gateway and REST API. This library gives you reasonable control over the interaction with Discord, allowing for complete customization of your bot or application.

Basic ping-pong bot example:
```php
use Ragnarok\Fenrir\Bitwise\Bitwise;
use Ragnarok\Fenrir\Constants\Events;
use Ragnarok\Fenrir\Discord;
use Ragnarok\Fenrir\Enums\Intent;
use Ragnarok\Fenrir\Gateway\Events\MessageCreate;
use Ragnarok\Fenrir\Rest\Helpers\Channel\MessageBuilder;

require './vendor/autoload.php';

$discord = new Discord('TOKEN');

$discord
    ->withGateway(Bitwise::from(
        Intent::GUILD_MESSAGES,
        Intent::DIRECT_MESSAGES,
        Intent::MESSAGE_CONTENT,
    ))
    ->withRest();

$discord->gateway->events->on(Events::MESSAGE_CREATE, function (MessageCreate $message) use ($discord) {
    if ($message->content === '!ping') {
        $discord->rest->channel->createMessage(
            $message->channel_id,
            (new MessageBuilder())
                ->setContent('pong!')
        );
    }
});

$discord->gateway->open(); // Nothing after this line is executed
```

## Rest, Gateway

Discord's API consists of two main components, Gateway and Rest. Both can be used independently in Fenrir.

Generally, it is recommended to initialize both. However, if you're operating in a HTTP webserver environment (Apache 2, nginx, etc), you should not use the Gateway. 

### Rest

Most actions you perform, responding to a command, sending a message, etc, make use of Discord's REST API. This uses regular ol' HTTP(s) and does not require a long-lived process.

You can initialize rest using `$discord->withRest()`. This will make REST calls immediately available through `$discord->rest`.

### Gateway

For receiving realtime data and events from Discord, Gateway is used. This uses [websockets](https://en.wikipedia.org/wiki/WebSocket) and requires a long-lived process.

You can initialize the gateway using `$discord->withGateway(...)`. This gets everything ready to connect but does not immediately start the connection.

To actually open the websocket connection and start receiving events, call `$discord->gateway->open()`. **This function blocks further execution of your app. Any lines of code after this one will not be executed. You should register all your listeners before**

