Intents are used to limit which events get sent to your bot. When an intent is not specified, Discord will not sent the associated events at all, saving bandwidth and processing power.

*Note: If you have no listener set for a specific event, Fenrir will also discard this event early on to save on processing power. This may influence funky ways to listen to events*

In order to specify which intents to use, use `Ragnarok\Fenrir\Bitwise\Bitwise`.