```TypeScript
interface ChatMessage {
    Login?: string;
    Message: string;
    Time?: number;
}
```
```JavaScript
// client -> server
ws.send(JSON.stringify({
	Type: "CHAT_MESSAGE",
	Payload: {
		Message: "Hello World"
	}
}));
// server -> client
{
	Type: "CHAT_MESSAGE",
	Payload: {
		Login: "admin2018",
		Message: "Hello World",
		Time: 1515144030
	}
}
```