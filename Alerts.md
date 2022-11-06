## Routes

### Alerts

*GET: `/api/v1/alerts`*

*Response:*

```json
{
  "data": [
    {
      "id": 2089309,
      "code": "2746E044-CD3E-030C-E5E4-9ED039D1C6CA",
      "timestamp": "2022-11-03 00:05:02",
      "target_timestamp": "2022-11-02 00:00:00",
      "key": 4,
      "text": "O número médio de passos dos ultimos 7 dias caiu 72% em relação a média das semanas anteriores.",
      "severity": 4,
      "approved": null
    },
    {
      "id": 2089307,
      "code": "727C7CAA-BEC3-D79F-5B38-50FE398BED0F",
      "timestamp": "2022-11-03 00:05:02",
      "target_timestamp": "2022-11-02 00:00:00",
      "key": 4,
      "text": "O número médio de passos dos últimos 7 dias é de 2339",
      "severity": 3,
      "approved": null
    },
    ...
  ],
  "links": {
  "first": "https:\/\/api.philo.solutions\/api\/v1\/alerts?page=1",
  "last": "https:\/\/api.philo.solutions\/api\/v1\/alerts?page=71",
  "prev": null,
  "next": "https:\/\/api.philo.solutions\/api\/v1\/alerts?page=2"
  },
  "links": {
    "first": "https:\/\/api.philo.solutions\/api\/v1\/alerts?page=1",
    "last": "https:\/\/api.philo.solutions\/api\/v1\/alerts?page=71",
    "prev": null,
    "next": "https:\/\/api.philo.solutions\/api\/v1\/alerts?page=2"
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 71,
    "links": [
      {
        "url": null,
        "label": "&laquo; Previous",
        "active": false
      },
      {
        "url": "https:\/\/api.philo.solutions\/api\/v1\/alerts?page=1",
        "label": "1",
        "active": true
      },
      ...
      {
        "url": "https:\/\/api.philo.solutions\/api\/v1\/alerts?page=2",
        "label": "Next &raquo;",
        "active": false
      }
    ],
    "path": "https:\/\/api.philo.solutions\/api\/v1\/alerts",
    "per_page": "100",
    "to": 100,
    "total": 7039
  }
}
```

## Allowed parameters
