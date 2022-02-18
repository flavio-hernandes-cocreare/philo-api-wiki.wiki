Description of all routes related to user sleep data.

**Table of Contents**

- [Routes](#routes)
  - [Sleep Amount](#sleep-amount)
  - [Sleep Statistics](#sleep-statistics)

---

## Routes
Every protected routes must be authenticated with the bearer token in request's header, available on the authentication route [Login](https://github.com/paulo-cocreare/api/wiki/Authentication#login).

### Sleep Amount

*GET: `/api/user/sleep/{date?}`*

> If `date` is null, the api will assign today's value.

*Response:*

```json
{
    "data": {
        "goal": {
            "sleep_at": "22:30:00",
            "wake_up_at": "08:00:00",
            "sleep_hours": "08:23:00"
        }
        "slept_at": "2021-11-01T01:02:00.000000Z",
        "woke_up_at": "2021-11-01T11:00:00.000000Z",
        "light_sleep_time": 116,
        "dream_sleep_time": 138,
        "deep_sleep_time": 345,
        "total_sleep_time": 599,
        "values": [
            {
                "timestamp": "2021-10-31T22:02:00.000000Z",
                "value": 3
            },
            {
                "timestamp": "2021-10-31T22:03:00.000000Z",
                "value": 3
            },
            ...
            {
                "timestamp": "2021-11-01T08:00:00.000000Z",
                "value": 3
            }
        ]
    }
}
```

### Sleep Statistics

*GET: `/api/user/sleep/statistics`*

*Response:*

```json
{
	"data": {
		"timestamp": "2022-02-14T05:07:00.000000Z",
		"fall_asleep_time": "2022-02-13T20:33:00.000000Z",
		"wakeup_time": "2022-02-14T05:07:00.000000Z",
		"light_sleep_time": 255,
		"deep_sleep_time": 124,
		"dream_time": 135,
		"awake_time": 0,
		"all_sleep_time": 514,
		"wakeup_count": 0,
		"deep_sleep_part": 61,
		"sleep_score": 80,
		"sleep_latency": 2147483647,
		"go_bed_time": "1969-12-31T21:00:00.000000Z",
		"sleep_efficiency": 0
	}
}
```

### Propriedades
| timestamp        | datetime | Data da captura dos dados        |
|------------------|----------|----------------------------------|
| fall_asleep_time | datetime | Hora em que o usuário adormeceu  |
| wakeup_time      | datetime | Hora em que o usuário acordou    |
| light_sleep_time | int      | Duração do sono leve             |
| deep_sleep_time  | int      | Duração do sono profundo         |
| dream_time       | int      | Duração do sono sonho            |
| awake_time       | int      | Duração do despertar             |
| all_sleep_time   | int      | Total do tempo de sono           |
| wakeup_count     | int      | Total do tempo acordado          |
| deep_sleep_part  | int      | Total do tempo de sono profundo  |
| sleep_score      | int      | Nota para o sono                 |
| sleep_latency    | int      |                                  |
| go_bed_time      | datetime | Hora em que o usuário foi dormir |
| sleep_efficiency | int      | Eficiencia do sono               |
