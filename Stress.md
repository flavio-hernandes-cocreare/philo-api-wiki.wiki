Description of all routes related to user stress data.

**Table of Contents**

- [Routes](#routes)
  - [Stress Amount](#stress-amount)

---

## Routes
Every protected routes must be authenticated with the bearer token in request's header, available on the authentication route [Login](https://github.com/paulo-cocreare/api/wiki/Authentication#login).

### Stress Amount

*GET: `/api/user/stress/{date?}`*

> If `date` is null, the api will assign today's value.

*Response:*

```json
{
    "data": {
        "average": 30,
        "values": [
            {
                "timestamp": "2021-11-02T03:05:00.000000Z",
                "value": 2
            },
            ...
        ],
        "per_hour": {
            "00": 47,
            "01": 42,
            "02": 42,
            "03": 40,
            "04": 37,
            "05": 34,
            "06": 39,
            "07": 43,
            "08": 0,
            "09": 0,
            "10": 0,
            "11": 0,
            "12": 0,
            "13": 50,
            "14": 42,
            "15": 47,
            "16": 50,
            "17": 44,
            "18": 39,
            "19": 36,
            "20": 46,
            "21": 45,
            "22": 45,
            "23": 28
        },
        "per_media": {
            "baixa": 37.31,
            "normal": 62.69,
            "media": 0,
            "alta": 0
        }
    }
}
```
