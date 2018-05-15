## Registration

```
POST /api/v1/register

{
	"username" : "mithin",
	"email": "mithin@sayonetech.com",
	"first_name" : "Mithin",
	"last_name" : "Thomas",
	"phone" : "9895257843",
	"password" : "asdf1234"

}

```

## Login

```
POST /api/v1/login

{
	"email" : "mithin@sayonetech.com",
	"password" : "asdf1234"
}

```
### Response Codes

* **200** - Success
* **401** - Not Authorised




