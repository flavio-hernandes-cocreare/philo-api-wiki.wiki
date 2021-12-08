Description of all routes related to user info data.

**Table of Contents**

- [Routes](#routes)
  - [Daily](#daily)

---

## Routes
Every protected routes must be authenticated with the bearer token in request's header, available on the authentication route [Login](https://github.com/paulo-cocreare/api/wiki/Authentication#login).

### Daily

*GET: `/api/user/info/daily/{date?}`*

> If `date` is null, the api will assign today's value.

*Response:*

```json
{
  "data": {
    "steps": {
      "amount": 3529,
      "goal": 8000,
      "calories": 13.212,
      "distance": 244
    },
    "heart_rate": {
      "minimum": 59,
      "maximum": 136,
      "average": 86,
      "last_measure": {
        "timestamp": "2021-08-03T02:56:00.000000Z",
        "value": 60
      }
    },
    "sleep": {
      "slept_at": "2021-08-02T01:42:00.000000Z",
      "woke_up_at": "2021-08-03T02:59:00.000000Z",
      "light_sleep_time": 195,
      "dream_sleep_time": 125,
      "deep_sleep_time": 180,
      "total_sleep_time": 1518,
      "goal": {
          "sleep_at": "22:30:00",
          "wake_up_at": "08:00:00",
          "sleep_hours": "08:23:00"
      }
    },
    "spo2": {
      "minimum": 93,
      "maximum": 100,
      "average": 98,
      "last_measure": {
        "timestamp": "2021-08-03T01:34:00.000000Z",
        "value": 100
      },
      "per_hour": {
        "15": 100,
        "16": 100,
        "17": 100,
        "18": 95,
        "19": 100,
        "20": 98,
        "21": 98
      }
    },
    "stress": {
      "minimum": 25,
      "maximum": 50,
      "average": 41,
      "last_measure": {
        "timestamp": "2021-08-03T02:37:00.000000Z",
        "value": 25
      },
      "per_hour": {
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
        "21": 45
      }
    },
    "weight": {
      "goal": 80,
      "last_measure": {
        "timestamp": null,
        "value": 0
      }
    }
  }
}
```

## Parameters

| Attribute  | Type   | Description                                                             |
|------------|--------|-------------------------------------------------------------------------|
| steps      | object | Dados sobre a quantidade/meta de passos. [Mais sobre passos](#steps)    |
| heart_rate | object | Dados sobre batimentos cardiacos. [Mais sobre heart rate](#heart-rate) |
| sleep      | object | Dados sobre o sono. [Mais sobre sono](#sleep)                           |
| spo2       | object | Dados sobre oxigenação saguínea. [Mais sobre spo2](#spo2)               |
| stress     | object | Dados sobre stress. [Mais sobre stress](#stress)                        |
| weight     | object | Dados sobre peso. [Mais sobre peso](#weight)                            |

### Steps
| Attribute | Type   | Description                         |
|-----------|--------|-------------------------------------|
| amount    | int    | Total de passos no dia.             |
| goal      | int    | Meta de passos no dia.              |
| calories  | double | Total de calorias gasta no dia.     |
| distance  | double | Distancia total percorrida no dia.  |

### Heart rate
| Attribute    | Type   | Description                                 |
|--------------|--------|---------------------------------------------|
| minimum      | int    | Menor batimento registrado para o dia.      |
| maximum      | int    | Maior batimento registrado para o dia.      |
| average      | int    | Média de batimentos registrados para o dia. |
| last_measure | object | Dados do último monitoramento recebido.     |

### Sleep
| Attribute        | Type      | Description                                               |
|------------------|-----------|-----------------------------------------------------------|
| slept_at         | timestamp | Data/hora da primeira captura do sono.                    |
| woke_up_at       | timestamp | Data/hora da última captura do sono.                      |
| light_sleep_time | int       | Quantidade de vezes que foi capturado como sono leve.     |
| dream_sleep_time | int       | Quantidade de vezes que foi capturado como sonhando.      |
| deep_sleep_time  | int       | Quantidade de vezes que foi capturado como sono pesado.   |
| total_sleep_time | int       | Quantidade de vezes que o sistema capturou dados de sono. |
| goal             | time      | Meta para o sono diário                                   |

### Spo2
| Attribute    | Type   | Description                             |
|--------------|--------|-----------------------------------------|
| minimum      | int    | Porcentagem minima de oxigenação.       |
| maximum      | int    | Porcentagem máxima de oxigenação.       |
| average      | int    | Media de oxigenação no dia.             |
| last_measure | object | Dados do último monitoramento recebido. |
| per_hour     | object | Média agrupada por hora (últimas 10h).  |

### Stress
| Attribute    | Type   | Description                             |
|--------------|--------|-----------------------------------------|
| minimum      | int    | Minimo de stress registrado para o dia. |
| maximum      | int    | Máximo de stress registrado para o dia. |
| average      | int    | Media de stress registrado para o dia.  |
| last_measure | object | Dados do último monitoramento recebido. |
| per_hour     | object | Média agrupada por hora (últimas 10h).  |

### Weight

| Attribute    | Type   | Description                             |
|--------------|--------|-----------------------------------------|
| goal         | double | Meta de peso.                           |
| last_measure | object | Dados do último monitoramento recebido. |