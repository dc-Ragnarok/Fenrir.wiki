Below you can see all available events in Fenrir.

To listen to a specific event, you can use the following:
```php
use Exan\Fenrir\Constants\Events;
use Exan\Fenrir\Websocket\Events\Ready;

$discord->gateway->events->on(Events::ready, function (Ready $ready) {
    // ..
});
```

### Ready
Fired when the connection to Discord's gateway is initialized
```php
Events::READY => \Exan\Fenrir\Websocket\Events\Ready::class
```

### Application command permissions update
```php
Events::APPLICATION_COMMAND_PERMISSIONS_UPDATE => \Exan\Fenrir\Websocket\Events\ApplicationCommandPermissionsUpdate::class
```

### Auto moderation rule create
```php
Events::AUTO_MODERATION_RULE_CREATE => \Exan\Fenrir\Websocket\Events\AutoModerationRuleCreate::class
```

### Auto moderation rule update
```php
Events::AUTO_MODERATION_RULE_UPDATE => \Exan\Fenrir\Websocket\Events\AutoModerationRuleUpdate::class
```

### Auto moderation rule delete
```php
Events::AUTO_MODERATION_RULE_DELETE => \Exan\Fenrir\Websocket\Events\AutoModerationRuleDelete::class
```

### Auto moderation action execution
```php
Events::AUTO_MODERATION_ACTION_EXECUTION => \Exan\Fenrir\Websocket\Events\AutoModerationActionExecution::class
```

### Channel create
```php
Events::CHANNEL_CREATE => \Exan\Fenrir\Websocket\Events\ChannelCreate::class
```

### Channel update
```php
Events::CHANNEL_UPDATE => \Exan\Fenrir\Websocket\Events\ChannelUpdate::class
```

### Channel delete
```php
Events::CHANNEL_DELETE => \Exan\Fenrir\Websocket\Events\ChannelDelete::class
```

### Channel pins update
```php
Events::CHANNEL_PINS_UPDATE => \Exan\Fenrir\Websocket\Events\ChannelPinsUpdate::class
```

### Thread create
```php
Events::THREAD_CREATE => \Exan\Fenrir\Websocket\Events\ThreadCreate::class
```

### Thread update
```php
Events::THREAD_UPDATE => \Exan\Fenrir\Websocket\Events\ThreadUpdate::class
```

### Thread delete
```php
Events::THREAD_DELETE => \Exan\Fenrir\Websocket\Events\ThreadDelete::class
```

### Thread list sync
```php
Events::THREAD_LIST_SYNC => \Exan\Fenrir\Websocket\Events\ThreadListSync::class
```

### Thread member update
```php
Events::THREAD_MEMBER_UPDATE => \Exan\Fenrir\Websocket\Events\ThreadMemberUpdate::class
```

### Thread members update
```php
Events::THREAD_MEMBERS_UPDATE => \Exan\Fenrir\Websocket\Events\ThreadMembersUpdate::class
```

### Guild create
```php
Events::GUILD_CREATE => \Exan\Fenrir\Websocket\Events\GuildCreate::class
```

### Guild update
```php
Events::GUILD_UPDATE => \Exan\Fenrir\Websocket\Events\GuildUpdate::class
```

### Guild delete
```php
Events::GUILD_DELETE => \Exan\Fenrir\Websocket\Events\GuildDelete::class
```

### Guild ban add
```php
Events::GUILD_BAN_ADD => \Exan\Fenrir\Websocket\Events\GuildBanAdd::class
```

### Guild ban remove
```php
Events::GUILD_BAN_REMOVE => \Exan\Fenrir\Websocket\Events\GuildBanRemove::class
```

### Guild emojis update
```php
Events::GUILD_EMOJIS_UPDATE => \Exan\Fenrir\Websocket\Events\GuildEmojisUpdate::class
```

### Guild stickers update
```php
Events::GUILD_STICKERS_UPDATE => \Exan\Fenrir\Websocket\Events\GuildStickersUpdate::class
```

### Guild integration update
```php
Events::GUILD_INTEGRATIONS_UPDATE => \Exan\Fenrir\Websocket\Events\GuildIntegrationsUpdate::class
```

### Guild member add
```php
Events::GUILD_MEMBER_ADD => \Exan\Fenrir\Websocket\Events\GuildMemberAdd::class
```

### Guild member remove
```php
Events::GUILD_MEMBER_REMOVE => \Exan\Fenrir\Websocket\Events\GuildMemberRemove::class
```

### Guild member update
```php
Events::GUILD_MEMBER_UPDATE => \Exan\Fenrir\Websocket\Events\GuildMemberUpdate::class
```

### Guild members chunk
```php
Events::GUILD_MEMBERS_CHUNK => \Exan\Fenrir\Websocket\Events\GuildMembersChunk::class
```

### Guild role create
```php
Events::GUILD_ROLE_CREATE => \Exan\Fenrir\Websocket\Events\GuildRoleCreate::class
```

### Guild role update
```php
Events::GUILD_ROLE_UPDATE => \Exan\Fenrir\Websocket\Events\GuildRoleUpdate::class
```

### Guild role delete
```php
Events::GUILD_ROLE_DELETE => \Exan\Fenrir\Websocket\Events\GuildRoleDelete::class
```

### Guild scheduled event create
```php
Events::GUILD_SCHEDULED_EVENT_CREATE => \Exan\Fenrir\Websocket\Events\GuildScheduledEventCreate::class
```

### Guild scheduled event update
```php
Events::GUILD_SCHEDULED_EVENT_UPDATE => \Exan\Fenrir\Websocket\Events\GuildScheduledEventUpdate::class
```

### Guild scheduled event delete
```php
Events::GUILD_SCHEDULED_EVENT_DELETE => \Exan\Fenrir\Websocket\Events\GuildScheduledEventDelete::class
```

### Guild scheduled event user add
```php
Events::GUILD_SCHEDULED_EVENT_USER_ADD => \Exan\Fenrir\Websocket\Events\GuildScheduledEventUserAdd::class
```

### Guild scheduled event user remove
```php
Events::GUILD_SCHEDULED_EVENT_USER_REMOVE => \Exan\Fenrir\Websocket\Events\GuildScheduledEventUserRemove::class
```

### Integration create
```php
Events::INTEGRATION_CREATE => \Exan\Fenrir\Websocket\Events\IntegrationCreate::class
```

### Integration update
```php
Events::INTEGRATION_UPDATE => \Exan\Fenrir\Websocket\Events\IntegrationUpdate::class
```

### Integration delete
```php
Events::INTEGRATION_DELETE => \Exan\Fenrir\Websocket\Events\IntegrationDelete::class
```

### Interaction create
```php
Events::INTERACTION_CREATE => \Exan\Fenrir\Websocket\Events\InteractionCreate::class
```

### Invite create
```php
Events::INVITE_CREATE => \Exan\Fenrir\Websocket\Events\InviteCreate::class
```

### Invite delete
```php
Events::INVITE_DELETE => \Exan\Fenrir\Websocket\Events\InviteDelete::class
```

### Message create
```php
Events::MESSAGE_CREATE => \Exan\Fenrir\Websocket\Events\MessageCreate::class
```

### Message update
```php
Events::MESSAGE_UPDATE => \Exan\Fenrir\Websocket\Events\MessageUpdate::class
```

### Message delete
```php
Events::MESSAGE_DELETE => \Exan\Fenrir\Websocket\Events\MessageDelete::class
```

### Message delete bulk
```php
Events::MESSAGE_DELETE_BULK => \Exan\Fenrir\Websocket\Events\MessageDeleteBulk::class
```

### Message reaction add
```php
Events::MESSAGE_REACTION_ADD => \Exan\Fenrir\Websocket\Events\MessageReactionAdd::class
```

### Message reaction remove
```php
Events::MESSAGE_REACTION_REMOVE => \Exan\Fenrir\Websocket\Events\MessageReactionRemove::class
```

### Message reaction remove all
```php
Events::MESSAGE_REACTION_REMOVE_ALL => \Exan\Fenrir\Websocket\Events\MessageReactionRemoveAll::class
```

### Message reaction remove emoji
```php
Events::MESSAGE_REACTION_REMOVE_EMOJI => \Exan\Fenrir\Websocket\Events\MessageReactionRemoveEmoji::class
```

### Presence update
```php
Events::PRESENCE_UPDATE => \Exan\Fenrir\Websocket\Events\PresenceUpdate::class
```

### Stage instance create
```php
Events::STAGE_INSTANCE_CREATE => \Exan\Fenrir\Websocket\Events\StageInstanceCreate::class
```

### Stage instance update
```php
Events::STAGE_INSTANCE_UPDATE => \Exan\Fenrir\Websocket\Events\StageInstanceUpdate::class
```

### Stage instance delete
```php
Events::STAGE_INSTANCE_DELETE => \Exan\Fenrir\Websocket\Events\StageInstanceDelete::class
```

### Typing start
```php
Events::TYPING_START => \Exan\Fenrir\Websocket\Events\TypingStart::class
```

### User update
```php
Events::USER_UPDATE => \Exan\Fenrir\Websocket\Events\UserUpdate::class
```

### Voice state update
```php
Events::VOICE_STATE_UPDATE => \Exan\Fenrir\Websocket\Events\VoiceStateUpdate::class
```

### Voice server update
```php
Events::VOICE_SERVER_UPDATE => \Exan\Fenrir\Websocket\Events\VoiceServerUpdate::class
```

### Webhooks update
```php
Events::WEBHOOKS_UPDATE => \Exan\Fenrir\Websocket\Events\WebhooksUpdate::class
```

### Raw
Every incoming event in a barebones manner. Only when explicitly enabled
```php
Events::RAW => \Exan\Fenrir\Websocket\Objects\Payload::class
```

To enable raw events, pass `raw: true` in the initialization of the gateway connection
```php
$discord = (new Discord(
    'TOKEN',
    $logger
))->withGateway(
    $intents,
    raw: true
)->withRest();
```