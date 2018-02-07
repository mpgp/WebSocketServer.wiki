```TypeScript
interface ChatMessage {
    Message: string;
    Time?: string;
    Login?: string;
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
		Message: "Hello World",
		Time: 1515144030,
		Login: "admin2018"
	}
}
```