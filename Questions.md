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
                ...
	]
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