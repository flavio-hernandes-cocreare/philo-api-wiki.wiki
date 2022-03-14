Description of all routes related to user goal data.

Every protected routes must be authenticated with the bearer token in request's header, available on the authentication route [Login](https://github.com/paulo-cocreare/api/wiki/Authentication#login).

### All user questions

*GET: `/api/user/questions`*
*Response:*

```json
{
  "total_steps": 13,
  "data": [
    {
      "id": 13,
      "step": 1,
      "title": "Sobre sua saúde",
      "questions": [
        {
          "id": 31,
          "question": "Peso",
          "sequence": 25,
          "type": "decimal",
          "require_option_id": null,
          "step_id": 13,
          "answers": [],
          "options": [],
          "required": null
        },
        {
          "id": 32,
          "question": "Altura",
          "sequence": 26,
          "type": "decimal",
          "require_option_id": null,
          "step_id": 13,
          "answers": [],
          "options": [],
          "required": null
        }
      ]
    },
    {
      "id": 1,
      "step": 2,
      "title": "Sobre sua saúde",
      "questions": [
        {
          "id": 1,
          "question": "Em geral você diria que sua saúde é?",
          "sequence": 0,
          "type": "radio",
          "require_option_id": null,
          "step_id": 1,
          "answers": [
            {
              "id": 2,
              "user_id": 38,
              "question_id": 1,
              "option_id": 1,
              "answer": "Excelente",
              "created_at": "2022-03-13T23:17:05.000000Z",
              "updated_at": "2022-03-13T23:17:05.000000Z"
            }
          ],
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
        }
      ]
    }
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


## Question types
| Type     | Description                                        |
|----------|----------------------------------------------------|
| text     | Texto livre sem quebra de linha                    |
| textarea | Texto livre com quebra de linha                    |
| radio    | Lista de opções porém pode selecionar apenas uma   |
| checkbox | Lista de opções e multipla escolha                 |
| decimal  | Valor númerico que pode ter ponto de separação (.) |
| integer  | Valor númerico                                     |
| datetime | Data e hora                                        |

---
Hoje existe 4 tabelas que compoeem o sistema, são elas:
- question_steps = Utilizado para guardar as etapas do questionario
- questions = Utilizado para definir uma pergunta, essa mesma fica de baixo de um questionario
- question_options = Utilizado para definir as opções de resposta de uma pergunta, isso para quando a questão é do tipo (radio, checkbox)
- question_answers = Utilizado para armazenar as respostas do usuário para uma pergunta, quando a questão for do tipo checkbox, pode salvar mais de uma resposta para aquela questão

Observações
- As questões possuem um tipo que são eles (decimal, integer, datetime, text, textarea, radio e checkbox), sendo que pode existir novos no futuro.
- As questões possuem um campo "require_option_id" ele ser pra quando uma questão depende de outra por exemplo, pergunta ID 3 depende da pergunta de ID 2 com a resposta de ID 4
- Nas resposta só é necessario informar o "option_id" quando a pergunta for do tipo (radio, checkbox)