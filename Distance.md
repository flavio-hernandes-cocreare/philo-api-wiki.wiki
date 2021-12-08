Description of all routes related to user distance data.

**Table of Contents**

- [Routes](#routes)
  - [Distance Amount](#distance-amount)

---

## Routes

Every protected routes must be authenticated with the bearer token in request's header, available on the authentication route [Login](https://github.com/paulo-cocreare/api/wiki/Authentication#login).

### Distance Amount

*GET: `/api/user/distance/{date?}`*

> If `date` is null, the api will assign today's value.

*Response:*

```json
{
    "data": {
        "amount": 1897,
        "values": [
            {
                "timestamp": "2021-11-02T03:05:00.000000Z",
                "value": 5
            },
            ...
        ]
    }
}
```
