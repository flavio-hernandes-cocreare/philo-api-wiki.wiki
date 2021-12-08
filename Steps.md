Description of all routes related to user steps data.

**Table of Contents**

- [Routes](#routes)
  - [Steps Amount](#steps-amount)

---

## Routes
Every protected routes must be authenticated with the bearer token in request's header, available on the authentication route [Login](https://github.com/paulo-cocreare/api/wiki/Authentication#login).

### Steps Amount

*GET: `/api/user/steps/{date?}`*

> If `date` is null, the api will assign today's value.

*Response:*

```json
{
    "data": {
        "amount": 2288,
        "values": [
            {
                "timestamp": "2021-11-02T03:05:00.000000Z",
                "value": 37
            },
            ...
        ]
    }
}
```
