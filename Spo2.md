Description of all routes related to user spo2 data.

**Table of Contents**

- [Routes](#routes)
  - [Spo2 Amount](#spo2-amount)

---

## Routes
Every protected routes must be authenticated with the bearer token in request's header, available on the authentication route [Login](https://github.com/paulo-cocreare/api/wiki/Authentication#login).

### Spo2 Amount

*GET: `/api/user/spo2/{date?}`*

> If `date` is null, the api will assign today's value.

*Response:*

```json
{
    "data": {
        "minimum": 96,
        "maximum": 100,
        "average": 99,
        "values": [
            {
                "timestamp": "2021-11-02T03:04:00.000000Z",
                "value": 100
            },
            ...
        ]
    }
}
```
