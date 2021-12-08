Description of all routes related to user speed data.

**Table of Contents**

- [Routes](#routes)
  - [Speed Amount](#speed-amount)

---

## Routes
Every protected routes must be authenticated with the bearer token in request's header, available on the authentication route [Login](https://github.com/paulo-cocreare/api/wiki/Authentication#login).

### Speed Amount

*GET: `/api/user/speed/{date?}`*

> If `date` is null, the api will assign today's value.

*Response:*

```json
{
    "data": {
        "minimum": 0.5,
        "maximum": 4,
        "average": 2.35,
        "values": [
            {
                "timestamp": "2021-11-02T00:02:00.000000Z",
                "value": "4.00"
            },
            ...
        ]
    }
}
```
