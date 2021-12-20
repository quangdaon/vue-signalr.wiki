The plugin accepts a configuration object with the following values:

## url

Required: Yes

The address to your SignalR hub.

## disconnected

Required: No

Callback to trigger when the connection is lost or the connection fails to connect. I used a redirect here, but you can probably get creative with some fancy state management or something.

```typescript
createApp(App)
  .use(VueSignalR, {
    url: 'http://localhost:5000/signalr',
    disconnected() {
      router.push('/disconnected');
    }
  })
  .mount('#app');
```

## reconnected

Required: No

Callback to trigger when the connection is reestablished.

## accessTokenFactory

Required: No

Factory that returns an access token to pas to the hub.

## prebuild

Required: No

If the built-in configuration options are not enough for you, Vue SignalR exposes both the connection and the builder itself. In order to hook into the builder, you need to pass a `prebuild` method in the configuration object upon initialization. For example:

```typescript
createApp(App)
  .use(VueSignalR, {
    url: 'http://localhost:5000/signalr',
    prebuild(builder: HubConnectionBuilder) {
      builder.configureLogging(LogLevel.Information);
    }
  })
  .mount('#app');
```

## automaticReconnect

Required: No | Default: false

When true, the connection will automatically attempt to reconnect.

## automaticUnsubscribe

Required: No | Default: true

When true, events will automatically be unsubscribed when a component is destroyed.

Automatic unsubscribe can also be configured per-basis by passing a third boolean argument to `signalr.on`. This option will always take precendence over the initial configuration, so regardless of whether it's enabled or not, `true` will always automatically unsubscribe, and `false` will always prevent it.

```typescript
// Unsubscribes
signalr.on(MessageReceived, messageReceivedCallback, true);

// Does not unsubscribe
signalr.on(MessageReceived, messageReceivedCallback, false);
```