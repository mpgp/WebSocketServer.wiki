```TypeScript
interface UserConnectionMessage {
    Login: string;
    Status: string;
}
```
```JavaScript
// server -> client
{
	Type: "USER_CONNECTION_MESSAGE",
	Payload: {
		Login: "admin2018",
		Status: "CONNECT"
	}
}
```
```JavaScript
// server -> client
{
	Type: "USER_CONNECTION_MESSAGE",
	Payload: {
		Login: "admin2018",
		Status: "DISCONNECT"
	}
}
```