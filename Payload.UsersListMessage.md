```TypeScript
interface UsersListMessage {
    UsersList?: string[];
}
```
```JavaScript
// client -> server
ws.send(JSON.stringify({
	Type: "USERS_LIST_MESSAGE"
}));
// server -> client
{
	Type: "USERS_LIST_MESSAGE",
	Payload: {
		["admin2018", "randomuser", "qwerty..."]
	}
}
```