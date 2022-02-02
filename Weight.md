Description of all routes related to user weight data.

**Table of Contents**

- [Routes](#routes)
  - [Weight Amount](#weight-amount)
  - [Store Weight](#store-a-weight)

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
		"goal": 112,
		"timestamp": "2021-07-19T09:01:00.000000Z",
		"weight": 79.25,
		"bmi": 27.4,
		"body_fat": 24.251,
		"body_fat_rate": 30.6,
		"muscle_mass": 52.39,
		"basal_metabolism": 1535,
		"moisture": 35.19,
		"moisture_rate": 44.4,
		"visceral_fat_level": 15,
		"bone_salt": 2.87,
		"protein_rate": 21.37855,
		"body_age": 54,
		"body_score": 69,
		"skeletal_musclel_mass": 29.86,
		"impedance": 543.3
	}
}
```
## Properties
| Attribute             | Type     | Description                       |
|-----------------------|----------|-----------------------------------|
| goal                  | double   | Meta de peso.                     |
| timestamp             | datetime | Data da última coleta sobre peso. |
| weight                | double   | Peso atual.                       |
| bmi                   | double   | IMC                               |
| body_fat              | double   | Gordura corporal                  |
| body_fat_rate         | double   | % de gordural relacionada ao peso |
| muscle_mass           | double   | Massa muscular                    |
| basal_metabolism      | double   | Metabolismo base                  |
| moisture              | double   | Quantidade de aguá                |
| moisture_rate         | double   | % de aguá relacionada ao peso     |
| visceral_fat_level    | double   | % de gordura visceral             |
| bone_salt             | double   | % óssea                           |
| protein_rate          | double   | % de proteina                     |
| body_age              | int      | Idade corporal                    |
| body_score            | double   | Pontuação corporal                |
| skeletal_musclel_mass | double   | Massa muscular esquelética        |
| impedance             | double   | Impêdancia média                  |


### Store a weight

*POST`/api/user/weight`*

> only body_weight is required*.
> the field that is not informed will be filled with the value of the last reading

*request:*

```json
{
    "body_weight": 79.25,
    "bmi": 27.4,
    "body_fat": 24.251,
    "body_fat_rate": 30.6,
    "muscle_mass": 52.39,
    "basal_metabolism": 1535,
    "moisture": 35.19,
    "moisture_rate": 44.4,
    "visceral_fat_level": 15,
    "bone_salt": 2.87,
    "protein_rate": 21.37855,
    "body_age": 54,
    "body_score": 69,
    "skeletal_musclel_mass": 29.86,
    "impedance": 543.3
}
```

*response:*

```json
{
    "data": {
        "id": 25075,
        "code": "40B79B42-188C-EE4A-8ECC-B8E338693157",
        "body_weight": 79.25,
        "bmi": 27.4,
        "body_fat": 24.2505,
        "body_fat_rate": 30.6,
        "muscle_mass": 52.39,
        "basal_metabolism": 1535,
        "moisture": 35.187,
        "moisture_rate": 44.4,
        "visceral_fat_level": 15,
        "bone_salt": 2.87,
        "protein_rate": 21.37855,
        "body_age": 54,
        "body_score": 69,
        "skeletal_musclel_mass": 29.86,
        "impedance": 543.3,
        "timestamp": "2022-02-02T00:33:22.000000Z"
    }
}
```