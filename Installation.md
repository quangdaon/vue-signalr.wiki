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