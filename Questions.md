Description of all routes related to user goal data.

Every protected routes must be authenticated with the bearer token in request's header, available on the authentication route [Login](https://github.com/paulo-cocreare/api/wiki/Authentication#login).

### All user questions

* GET: `/api/user/questions`*
*Response:*

```json
{
	"data": [
		{
			"id": 1,
			"question": "Em geral você diria que sua saúde é?",
			"step": 1,
			"sequence": 0,
			"type": "option",
			"require_option_id": null,
			"answer": {
				"id": 1,
				"user_id": 11,
				"question_id": 1,
				"option_id": 1,
				"answer": "Excelent",
				"created_at": "2022-02-28T20:41:27.000000Z",
				"updated_at": "2022-02-28T20:41:27.000000Z"
			},
			"options": [
				{
					"id": 1,
					"question_id": 1,
					"name": "Excelente",
					"sequence": 0
				},
				{
					"id": 2,
					"question_id": 1,
					"name": "Muito Boa",
					"sequence": 1
				},
				{
					"id": 3,
					"question_id": 1,
					"name": "Boa",
					"sequence": 2
				},
				{
					"id": 4,
					"question_id": 1,
					"name": "Ruim",
					"sequence": 3
				},
				{
					"id": 5,
					"question_id": 1,
					"name": "Muito Ruim",
					"sequence": 4
				}
			],
			"required": null
		},
		{
			"id": 2,
			"question": "Em geral, você acredita que sua saúde pode melhorar?",
			"step": 2,
			"sequence": 1,
			"type": "option",
			"require_option_id": null,
			"answer": null,
			"options": [
				{
					"id": 6,
					"question_id": 2,
					"name": "Sim",
					"sequence": 0
				},
				{
					"id": 7,
					"question_id": 2,
					"name": "Não",
					"sequence": 1
				}
			],
			"required": null
		},
		{
			"id": 3,
			"question": "Você fuma na atualidade?",
			"step": 3,
			"sequence": 2,
			"type": "option",
			"require_option_id": null,
			"answer": null,
			"options": [
				{
					"id": 8,
					"question_id": 3,
					"name": "Sim",
					"sequence": 0
				},
				{
					"id": 9,
					"question_id": 3,
					"name": "Não",
					"sequence": 1
				}
			],
			"required": null
		},
		{
			"id": 4,
			"question": "Há quantos anos?",
			"step": 3,
			"sequence": 3,
			"type": "text",
			"require_option_id": 8,
			"answer": null,
			"options": [],
			"required": {
				"id": 8,
				"question_id": 3,
				"name": "Sim",
				"sequence": 0
			}
		},
		{
			"id": 5,
			"question": "Já fumou antes?",
			"step": 3,
			"sequence": 4,
			"type": "option",
			"require_option_id": null,
			"answer": null,
			"options": [
				{
					"id": 10,
					"question_id": 5,
					"name": "Sim",
					"sequence": 0
				},
				{
					"id": 11,
					"question_id": 5,
					"name": "Não",
					"sequence": 1
				}
			],
			"required": null
		},
		{
			"id": 6,
			"question": "Por quantos anos?",
			"step": 3,
			"sequence": 5,
			"type": "text",
			"require_option_id": 10,
			"answer": null,
			"options": [],
			"required": {
				"id": 10,
				"question_id": 5,
				"name": "Sim",
				"sequence": 0
			}
		},
		{
			"id": 7,
			"question": "Parou há quantos anos?",
			"step": 3,
			"sequence": 6,
			"type": "text",
			"require_option_id": 10,
			"answer": null,
			"options": [],
			"required": {
				"id": 10,
				"question_id": 5,
				"name": "Sim",
				"sequence": 0
			}
		},
		{
			"id": 8,
			"question": "Pratica alguma atividade física?",
			"step": 4,
			"sequence": 7,
			"type": "option",
			"require_option_id": null,
			"answer": null,
			"options": [
				{
					"id": 12,
					"question_id": 8,
					"name": "Sim",
					"sequence": 0
				},
				{
					"id": 13,
					"question_id": 8,
					"name": "Não",
					"sequence": 1
				}
			],
			"required": null
		},
		{
			"id": 9,
			"question": "Quantas vezes por semana?",
			"step": 4,
			"sequence": 8,
			"type": "option",
			"require_option_id": 12,
			"answer": null,
			"options": [
				{
					"id": 14,
					"question_id": 9,
					"name": "1 vez",
					"sequence": 0
				},
				{
					"id": 15,
					"question_id": 9,
					"name": "2 a 3 vezes",
					"sequence": 1
				},
				{
					"id": 16,
					"question_id": 9,
					"name": "Mais de 3 vezez",
					"sequence": 2
				}
			],
			"required": {
				"id": 12,
				"question_id": 8,
				"name": "Sim",
				"sequence": 0
			}
		},
		{
			"id": 10,
			"question": "Durante quantos minutos?",
			"step": 4,
			"sequence": 9,
			"type": "text",
			"require_option_id": 12,
			"answer": null,
			"options": [],
			"required": {
				"id": 12,
				"question_id": 8,
				"name": "Sim",
				"sequence": 0
			}
		},
		{
			"id": 11,
			"question": "Quasi exercícios você pratica.",
			"step": 4,
			"sequence": 10,
			"type": "options",
			"require_option_id": 12,
			"answer": null,
			"options": [
				{
					"id": 17,
					"question_id": 11,
					"name": "Caminhada",
					"sequence": 0
				},
				{
					"id": 18,
					"question_id": 11,
					"name": "Corrida",
					"sequence": 1
				},
				{
					"id": 19,
					"question_id": 11,
					"name": "Musculação",
					"sequence": 2
				},
				{
					"id": 20,
					"question_id": 11,
					"name": "Crossfit",
					"sequence": 3
				},
				{
					"id": 21,
					"question_id": 11,
					"name": "Dança",
					"sequence": 4
				},
				{
					"id": 22,
					"question_id": 11,
					"name": "Outro(s)",
					"sequence": 5
				}
			],
			"required": {
				"id": 12,
				"question_id": 8,
				"name": "Sim",
				"sequence": 0
			}
		},
		{
			"id": 12,
			"question": "Quais?",
			"step": 4,
			"sequence": 11,
			"type": "text",
			"require_option_id": 22,
			"answer": null,
			"options": [],
			"required": {
				"id": 22,
				"question_id": 11,
				"name": "Outro(s)",
				"sequence": 5
			}
		},
		{
			"id": 13,
			"question": "Você é hipertenso?",
			"step": 5,
			"sequence": 12,
			"type": "option",
			"require_option_id": null,
			"answer": null,
			"options": [
				{
					"id": 23,
					"question_id": 13,
					"name": "Sim",
					"sequence": 0
				},
				{
					"id": 24,
					"question_id": 13,
					"name": "Não",
					"sequence": 1
				}
			],
			"required": null
		},
		{
			"id": 14,
			"question": "Quais medicamentos utilizados?",
			"step": 5,
			"sequence": 13,
			"type": "text",
			"require_option_id": 23,
			"answer": null,
			"options": [],
			"required": {
				"id": 23,
				"question_id": 13,
				"name": "Sim",
				"sequence": 0
			}
		},
		{
			"id": 15,
			"question": "Tem diabetes?",
			"step": 6,
			"sequence": 14,
			"type": "option",
			"require_option_id": null,
			"answer": null,
			"options": [
				{
					"id": 25,
					"question_id": 15,
					"name": "Sim",
					"sequence": 0
				},
				{
					"id": 26,
					"question_id": 15,
					"name": "Não",
					"sequence": 1
				}
			],
			"required": null
		},
		{
			"id": 16,
			"question": "Qual tipo?",
			"step": 6,
			"sequence": 15,
			"type": "text",
			"require_option_id": 25,
			"answer": null,
			"options": [],
			"required": {
				"id": 25,
				"question_id": 15,
				"name": "Sim",
				"sequence": 0
			}
		},
		{
			"id": 17,
			"question": "Quais medicamentos utilizados?",
			"step": 6,
			"sequence": 16,
			"type": "text",
			"require_option_id": 25,
			"answer": null,
			"options": [],
			"required": {
				"id": 25,
				"question_id": 15,
				"name": "Sim",
				"sequence": 0
			}
		},
		{
			"id": 18,
			"question": "Já foi diagnosticado com alteração de tireóide?",
			"step": 7,
			"sequence": 17,
			"type": "option",
			"require_option_id": null,
			"answer": null,
			"options": [
				{
					"id": 27,
					"question_id": 18,
					"name": "Sim, com hipotireodismo",
					"sequence": 0
				},
				{
					"id": 28,
					"question_id": 18,
					"name": "Sim, com hipertireoidismo",
					"sequence": 1
				},
				{
					"id": 29,
					"question_id": 18,
					"name": "Não, já fiz exames e não possuo alteração",
					"sequence": 2
				},
				{
					"id": 30,
					"question_id": 18,
					"name": "Nunca fiz exames",
					"sequence": 3
				}
			],
			"required": null
		},
		{
			"id": 19,
			"question": "Quais medicamentos utilizados para seu tratamento?",
			"step": 7,
			"sequence": 18,
			"type": "text",
			"require_option_id": 27,
			"answer": null,
			"options": [],
			"required": {
				"id": 27,
				"question_id": 18,
				"name": "Sim, com hipotireodismo",
				"sequence": 0
			}
		},
		{
			"id": 20,
			"question": "Quais medicamentos utilizados para seu tratamento?",
			"step": 7,
			"sequence": 19,
			"type": "text",
			"require_option_id": 28,
			"answer": null,
			"options": [],
			"required": {
				"id": 28,
				"question_id": 18,
				"name": "Sim, com hipertireoidismo",
				"sequence": 1
			}
		},
		{
			"id": 21,
			"question": "Ja apresentou, apresenta ou foi diagnosticado com alguma(s) das situações de saúde  ou alterações metabólicas listadas abaixo:\nSe sim, assinale todas aquelas se aplicam.\nSe não, assina-le a ultima alternativa",
			"step": 8,
			"sequence": 20,
			"type": "options",
			"require_option_id": null,
			"answer": null,
			"options": [
				{
					"id": 31,
					"question_id": 21,
					"name": "Arritimia Cardiaca",
					"sequence": 0
				},
				{
					"id": 32,
					"question_id": 21,
					"name": "Arteriosclerose",
					"sequence": 1
				},
				{
					"id": 33,
					"question_id": 21,
					"name": "Faço uso de marcapasso",
					"sequence": 2
				},
				{
					"id": 34,
					"question_id": 21,
					"name": "Implantei Stent",
					"sequence": 3
				},
				{
					"id": 35,
					"question_id": 21,
					"name": "Já tive infarto",
					"sequence": 4
				},
				{
					"id": 36,
					"question_id": 21,
					"name": "Já tive Acidente Vascular Cerebral (AVC)",
					"sequence": 5
				},
				{
					"id": 37,
					"question_id": 21,
					"name": "Colesterol alto (dislipidemia)",
					"sequence": 6
				},
				{
					"id": 38,
					"question_id": 21,
					"name": "Gordura no fígado (esteatose)",
					"sequence": 7
				},
				{
					"id": 39,
					"question_id": 21,
					"name": "Obesidade",
					"sequence": 8
				},
				{
					"id": 40,
					"question_id": 21,
					"name": "Osteoporose",
					"sequence": 9
				},
				{
					"id": 41,
					"question_id": 21,
					"name": "Bronquite",
					"sequence": 10
				},
				{
					"id": 42,
					"question_id": 21,
					"name": "Asma",
					"sequence": 11
				},
				{
					"id": 43,
					"question_id": 21,
					"name": "Rinite Alérgica",
					"sequence": 12
				},
				{
					"id": 44,
					"question_id": 21,
					"name": "Doença renal sob controle médico",
					"sequence": 13
				},
				{
					"id": 45,
					"question_id": 21,
					"name": "Faço hemodiálise",
					"sequence": 14
				},
				{
					"id": 46,
					"question_id": 21,
					"name": "Cálculo renal",
					"sequence": 15
				},
				{
					"id": 47,
					"question_id": 21,
					"name": "Enxaqueca",
					"sequence": 16
				},
				{
					"id": 48,
					"question_id": 21,
					"name": "Labirintite",
					"sequence": 17
				},
				{
					"id": 49,
					"question_id": 21,
					"name": "Alteração ou doença gastro intestinal",
					"sequence": 18
				},
				{
					"id": 50,
					"question_id": 21,
					"name": "Enxaqueca",
					"sequence": 19
				},
				{
					"id": 51,
					"question_id": 21,
					"name": "Outras doenças",
					"sequence": 20
				},
				{
					"id": 52,
					"question_id": 21,
					"name": "Não tenho conhecimento de nenhum problema de saúde até o momento",
					"sequence": 21
				}
			],
			"required": null
		},
		{
			"id": 22,
			"question": "Quais?",
			"step": 8,
			"sequence": 21,
			"type": "text",
			"require_option_id": 52,
			"answer": null,
			"options": [],
			"required": {
				"id": 52,
				"question_id": 21,
				"name": "Não tenho conhecimento de nenhum problema de saúde até o momento",
				"sequence": 21
			}
		},
		{
			"id": 23,
			"question": "Você já teve Covid?",
			"step": 9,
			"sequence": 22,
			"type": "option",
			"require_option_id": null,
			"answer": null,
			"options": [
				{
					"id": 53,
					"question_id": 23,
					"name": "Sim",
					"sequence": 0
				},
				{
					"id": 54,
					"question_id": 23,
					"name": "Não",
					"sequence": 1
				}
			],
			"required": null
		},
		{
			"id": 24,
			"question": "Quantas vezes?",
			"step": 9,
			"sequence": 23,
			"type": "text",
			"require_option_id": 53,
			"answer": null,
			"options": [],
			"required": {
				"id": 53,
				"question_id": 23,
				"name": "Sim",
				"sequence": 0
			}
		},
		{
			"id": 25,
			"question": "Quando?",
			"step": 9,
			"sequence": 24,
			"type": "text",
			"require_option_id": 53,
			"answer": null,
			"options": [],
			"required": {
				"id": 53,
				"question_id": 23,
				"name": "Sim",
				"sequence": 0
			}
		},
		{
			"id": 26,
			"question": "Após a doença, apresentou alguma sequela?",
			"step": 9,
			"sequence": 25,
			"type": "option",
			"require_option_id": null,
			"answer": null,
			"options": [
				{
					"id": 55,
					"question_id": 26,
					"name": "Sim",
					"sequence": 0
				},
				{
					"id": 56,
					"question_id": 26,
					"name": "Não",
					"sequence": 1
				}
			],
			"required": null
		},
		{
			"id": 27,
			"question": "Qual?",
			"step": 9,
			"sequence": 26,
			"type": "text",
			"require_option_id": 55,
			"answer": null,
			"options": [],
			"required": {
				"id": 55,
				"question_id": 26,
				"name": "Sim",
				"sequence": 0
			}
		},
		{
			"id": 28,
			"question": "Das afirmações abaixo, qual(is) delas se aplicam à você?",
			"step": 10,
			"sequence": 27,
			"type": "option",
			"require_option_id": null,
			"answer": null,
			"options": [
				{
					"id": 57,
					"question_id": 28,
					"name": "Tenho insônia",
					"sequence": 0
				},
				{
					"id": 58,
					"question_id": 28,
					"name": "Durmo em média de 6 a 8 horas por noite",
					"sequence": 1
				},
				{
					"id": 59,
					"question_id": 28,
					"name": "Tenho por hábito dormir sempre no mesmo horário",
					"sequence": 2
				},
				{
					"id": 60,
					"question_id": 28,
					"name": "Tenho um sono calmo e acordo no máximo duas vezes por noite",
					"sequence": 3
				},
				{
					"id": 61,
					"question_id": 28,
					"name": "Tenho um sono agitado",
					"sequence": 4
				},
				{
					"id": 62,
					"question_id": 28,
					"name": "Geralmente acordo mais que duas vezes por noite",
					"sequence": 5
				},
				{
					"id": 63,
					"question_id": 28,
					"name": "Às vezes acordo cansado depois de uma noite de sono",
					"sequence": 6
				},
				{
					"id": 64,
					"question_id": 28,
					"name": "Sinto muita ansiedade",
					"sequence": 7
				},
				{
					"id": 65,
					"question_id": 28,
					"name": "Tenho depressão ou às vezes sinto depressão",
					"sequence": 8
				}
			],
			"required": null
		},
		{
			"id": 29,
			"question": "Com que frequência consome bebidas que contem álcool?",
			"step": 11,
			"sequence": 28,
			"type": "option",
			"require_option_id": null,
			"answer": null,
			"options": [
				{
					"id": 66,
					"question_id": 29,
					"name": "Nunca",
					"sequence": 0
				},
				{
					"id": 67,
					"question_id": 29,
					"name": "Uma vez por mês ou menos",
					"sequence": 1
				},
				{
					"id": 68,
					"question_id": 29,
					"name": "Duas a quatro vezes por mês",
					"sequence": 2
				},
				{
					"id": 69,
					"question_id": 29,
					"name": "Duas a três vezes por semana",
					"sequence": 3
				},
				{
					"id": 70,
					"question_id": 29,
					"name": "Quatro ou mais vezes por semana",
					"sequence": 4
				}
			],
			"required": null
		},
		{
			"id": 30,
			"question": "Atualmente faz algum tratamento médico não mencionado acima ou possui alguma outra informação sobre sua saúde que gostaria de acrescentar, como por exemplo, alguma cirurgia a que foi submetido?",
			"step": 12,
			"sequence": 29,
			"type": "text",
			"require_option_id": null,
			"answer": null,
			"options": [],
			"required": null
		}
	]
}
```

### Update Goal Data

*PUT/POST: `/api/user/goal`*

*Body:*

> All parameters are optional.

```json
{
	"steps": 3602,
	"sleep_hours": "8:23",
	"weight": 112,
	"wake_up_at": "8:00",
	"sleep_at": "22:30"
}
```

*Response:*

```json
{
  "data": {
    "id": 1,
    "steps": 3602,
    "weight": 112,
    "sleep_hours": "08:23:00",
    "user_id": 11,
    "sleep_at": "22:30:00",
    "wake_up_at": "08:00:00"
  }
}
```

*PUT|POST: `/api/user/questions`*

*Request:*

```json
{
	"questions": [
		{
			"question_id": 1,
			"answer": "Excelent",
			"option_id": 1
		}
	]
}
```

*Response:*
```json
{
	"data": {
		"success": true
	}
}
```