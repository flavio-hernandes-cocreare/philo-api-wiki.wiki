Description of all routes related to user goal data.

Every protected routes must be authenticated with the bearer token in request's header, available on the authentication route [Login](https://github.com/paulo-cocreare/api/wiki/Authentication#login).

### Update Goal Data

*PUT/POST: `/api/user/goal`*

*Body:*

> All parameters are optional.

```json
{
	"steps": 3602,
	"sleep_hours": "8:23",
	"weight": 112,
	"wake_up_at": "8:00",
	"sleep_at": "22:30"
}
```

*Response:*

```json
{
  "data": {
    "id": 1,
    "steps": 3602,
    "weight": 112,
    "sleep_hours": "08:23:00",
    "user_id": 11,
    "sleep_at": "22:30:00",
    "wake_up_at": "08:00:00"
  }
}
```

*GET: `/api/user/goal`*

*Response:*

```json
{
  "data": {
    "id": 1,
    "steps": 3602,
    "weight": 112,
    "sleep_hours": "08:23:00",
    "user_id": 11,
    "sleep_at": "22:30:00",
    "wake_up_at": "08:00:00"
  }
}
```