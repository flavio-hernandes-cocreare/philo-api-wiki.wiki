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
        "timestamp": "2021-11-03T23:03:00.000000Z",
        "fall_asleep_time": "2021-11-03T22:00:00.000000Z",
        "wakeup_time": "2021-11-04T09:00:00.000000Z",
        "light_sleep_time": 402,
        "deep_sleep_time": 243,
        "dream_time": 351,
        "awake_time": 294,
        "all_sleep_time": null,
        "wakeup_count": null,
        "deep_sleep_part": null,
        "sleep_score": null,
        "sleep_latency": null,
        "go_bed_time": null,
        "sleep_efficiency": null
    }
}
```
