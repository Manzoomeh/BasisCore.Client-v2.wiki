Interface that represent connection string setting for supported providers

```typescript
export default interface IConnectionSetting {
  Connection: string;
  Heartbeat: string;
}
```

## Supported Providers:

- BasisCore WebServer - [WebConnectionOptions][0]
- WebSocket - [WebSocketConnectionOptions][1]
- LocalStorage - [LocalStorageConnectionOptions][2]
- Restful - [RESTConnectionOptions][3]

[0]: WebConnectionOptions
[1]: WebSocketConnectionOptions
[2]: LocalStorageConnectionOptions
[3]: RESTConnectionOptions
