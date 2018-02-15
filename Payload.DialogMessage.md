```TypeScript
interface DialogMessage {
    Login?: string;
    Message: string;
    Receiver: string;
    Time?: number;
}
```
```JavaScript
// client -> server
ws.send(JSON.stringify({
	Type: "DIALOG_MESSAGE",
	Payload: {
		Message: "Hello World",
		Receiver: "user2018"
	}
}));
// server -> client
{
	Type: "DIALOG_MESSAGE",
	Payload: {
		Login: "admin2018",
		Message: "Hello World",
		Receiver: "user2018",
		Time: 1515144030
	}
}
```