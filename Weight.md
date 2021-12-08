Description of all routes related to user weight data.

**Table of Contents**

- [Routes](#routes)
  - [Weight Amount](#weight-amount)

---

## Routes
Every protected routes must be authenticated with the bearer token in request's header, available on the authentication route [Login](https://github.com/paulo-cocreare/api/wiki/Authentication#login).

### Weight Amount

*GET: `/api/user/weight/{date?}`*

> If `date` is null, the api will assign today's value.

*Response:*

```json
{
    "data": {
        "values": [
            {
                "timestamp": "2021-11-02T00:04:00.000000Z",
                "weight": 79.25,
                "bmi": 27.40,
                "body_fat": 24.250,
                "body_fat_rate": 30.6,
                "muscle_mass": 52.39,
                "basal_metabolism": 1535,
                "moisture": 35.18,
                "moisture_rate": 44.4,
                "visceral_fat_level": 15,
                "bone_salt": 2.87,
                "protein_rate": 21.37855,
                "body_age": 54,
                "body_score": 69,
                "skeletal_musclel_mass": 29.86,
                "impedance": 543.3,
            },
            ...
        ]
    }
}
```
