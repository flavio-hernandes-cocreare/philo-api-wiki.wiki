Description of all routes related to user heart rate data.

**Table of Contents**

- [Routes](#routes)
  - [Heart Rate Amount](#heart-rate-amount)

---

## Routes

Every protected routes must be authenticated with the bearer token in request's header, available on the authentication route [Login](https://github.com/paulo-cocreare/api/wiki/Authentication#login).

### Heart Rate Amount

*GET: `/api/user/heartrate/{date?}`*

> If `date` is null, the api will assign today's value.

*Response:*

```json
{
    "data": {
        "minimum": 40,
        "maximum": 65,
        "average": 54,
        "values": [
            {
                "timestamp": "2021-11-01T03:07:00.000000Z",
                "value": 50
            },
            ...
        ]
    }
}
```
