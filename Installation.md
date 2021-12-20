This package is available on npm via:

```
npm i -S @quangdao/vue-signalr
```

To install in Vue 3:

```typescript
import { createApp } from 'vue';
import { VueSignalR } from '@quangdao/vue-signalr';
import App from './App.vue';

createApp(App)
  .use(VueSignalR, { url: 'http://localhost:5000/signalr' })
  .mount('#app');
```

### Configuration

The plugin accepts a configuration object with the following values:

| Property             | Required | Description                                                                                         |
| -------------------- | -------- | --------------------------------------------------------------------------------------------------- |
| url                  | Yes      | The address to your SignalR server                                                                  |
| disconnected         | No       | Callback to trigger when the connection is lost                                                     |
| reconnected          | No       | Callback to trigger when the connection is reestablished                                            |
| accessTokenFactory   | No       | Factory that returns an access token to pas to the hub                                              |
| prebuild             | No       | Hook to modify the connection builder before the connection is built                                     |
| automaticReconnect   | No       | When true, the connection will automatically attempt to reconnect; _Default: false_                    |
| automaticUnsubscribe | No       | When true, events will automatically be unsubscribed when a component is destroyed; _Default: true_ |

### Accessing SignalR Directly

If the built-in configuration options are not enough for you, Vue SignalR exposes both the connection and the builder itself. The connection is accessible through `signalr.connection` during normal usage (see [Usage](usage)). In order to hook into the builder, you need to pass a `prebuild` method in the configuration object upon initialization. For example:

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