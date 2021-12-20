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

The plugin accepts a configuration object with the following values. More details are available at: [Configuration](https://github.com/quangdaon/vue-signalr/wiki/02_Configuration)


| Property                  | Required | Description                                                                                      |
| ------------------------- | -------- | ------------------------------------------------------------------------------------------------ |
| [url][1]                  | Yes      | Address to your SignalR server                                                                   |
| [disconnected][2]         | No       | Callback when the connection is lost                                                             |
| [reconnected][3]          | No       | Callback when the connection is reestablished                                                    |
| [accessTokenFactory][4]   | No       | Factory that returns an access token to pass to the hub                                          |
| [prebuild][5]             | No       | Hook to modify the connection builder before the connection is built                             |
| [automaticReconnect][6]   | No       | _Default: false_: Whether the connection will automatically attempt to reconnect                 |
| [automaticUnsubscribe][7] | No       | _Default: true_: Whether events will automatically be unsubscribed when a component is destroyed |

[1]: https://github.com/quangdaon/vue-signalr/wiki/02_Configuration#url
[2]: https://github.com/quangdaon/vue-signalr/wiki/02_Configuration#disconnected
[3]: https://github.com/quangdaon/vue-signalr/wiki/02_Configuration#reconnected
[4]: https://github.com/quangdaon/vue-signalr/wiki/02_Configuration#accessTokenFactory
[5]: https://github.com/quangdaon/vue-signalr/wiki/02_Configuration#prebuild
[6]: https://github.com/quangdaon/vue-signalr/wiki/02_Configuration#automaticReconnect
[7]: https://github.com/quangdaon/vue-signalr/wiki/02_Configuration#automaticUnsubscribe
