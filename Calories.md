Description of all routes related to user calories data.

**Table of Contents**

- [Routes](#routes)
  - [Calories Amount](#calories-amount)

---

## Routes
Every protected routes must be authenticated with the bearer token in request's header, available on the authentication route [Login](https://github.com/paulo-cocreare/api/wiki/Authentication#login).

### Calories Amount

*GET: `/api/user/calories/{date?}`*

> If `date` is null, the api will assign today's value.

*Response:*

```json
{
    "data": {
        "amount": 205.63,
        "values": [
            {
                "timestamp": "2021-11-01T00:07:00.000000Z",
                "value": 8.97
            },
            ...
        ]
    }
}
```
