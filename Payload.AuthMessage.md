```TypeScript
interface AuthMessage {
    Message?: string;
    Status?: AuthStatusCode;
    UserName: string;
}
enum AuthStatusCode { ERROR, SUCCESS }
```
```JavaScript
// client -> server
ws.send(JSON.stringify({
	Type: "AUTH_MESSAGE",
	Payload: {
		AuthToken: "0d788151ccfb3c0"
	}
}));
// [success] server -> client
{
	Type: "AUTH_MESSAGE",
	Payload: {
		Status: 1
	}
}
// [error] server -> client
{
	Type: "AUTH_MESSAGE",
	Payload: {
		Message: "Error: the user name <admin2018> is already in use!",
		Status: 0
	}
}
```