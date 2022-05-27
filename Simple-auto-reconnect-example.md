```javascript
let ws;
const wsConnect = () => {
   ws = new WebSocket(url);
   ws.onclose = e => setTimeout(wsConnect, 2000);
};
wsConnect();
```