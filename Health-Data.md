Description of all routes related to user health data.

Every protected routes must be authenticated with the bearer token in request's header, available on the authentication route [Login](https://github.com/paulo-cocreare/api/wiki/Authentication#login).

### Update Health Data

*PUT/POST: `/api/user/health`*

*Body:*

> All parameters are optional.

```json
{
    "health_today": 3,
    "body_pain": 4,
    "pain_interferes_work": 5,
    "activities_interference": 3,
    "sick_more_other_people": 2,
    "healthy_another_person": 2,
    "health_will_worse": 2,
    "excellent_health": 2,
    "smoker": true,
    "smoker_how_long": 2,
    "practice_physical_activities": 4,
    "hypertensive": false,
    "medical_follow_up": false,
    "diabetic": true,
    "thyroid_alteration": 2,
    "cardiac": false,
    "heart_problems": 9,
    "other_heart_problems": "ABC",
    "blood_test_changes": 3,
    "signs_symptoms": 4,
    "covid_status": 1,
    "sleep_hours": 2,
    "notes": "Test",
    "weight": 86.120,
    "height": 1.62
}
```

*Response:*

```json
{
    "data": {
        "id": 1,
        "health_today": 3,
        "body_pain": 4,
        "pain_interferes_work": 5,
        "activities_interference": 3,
        "sick_more_other_people": 2,
        "healthy_another_person": 2,
        "health_will_worse": 2,
        "excellent_health": 2,
        "smoker": true,
        "smoker_how_long": 2,
        "practice_physical_activities": 4,
        "hypertensive": false,
        "medical_follow_up": false,
        "diabetic": true,
        "thyroid_alteration": 2,
        "cardiac": false,
        "heart_problems": 9,
        "other_heart_problems": "ABC",
        "blood_test_changes": 3,
        "signs_symptoms": 4,
        "covid_status": 1,
        "sleep_hours": 2,
        "notes": "Test",
        "weight": 86.120,
        "height": 1.62
    }
}
```

*GET: `/api/user/health`*

*Response:*

```json
{
    "data": {
        "id": 1,
        "user_id": 1,
        "health_today": 3,
        "body_pain": 4,
        "pain_interferes_work": 5,
        "activities_interference": 3,
        "sick_more_other_people": 2,
        "healthy_another_person": 2,
        "health_will_worse": 2,
        "excellent_health": 2,
        "smoker": true,
        "smoker_how_long": 2,
        "practice_physical_activities": 4,
        "hypertensive": false,
        "medical_follow_up": false,
        "diabetic": true,
        "thyroid_alteration": 2,
        "cardiac": false,
        "heart_problems": 9,
        "other_heart_problems": "ABC",
        "blood_test_changes": 3,
        "signs_symptoms": 4,
        "covid_status": 1,
        "sleep_hours": 2,
        "notes": "Test",
        "weight": 86.120,
        "height": 1.62
    }
}
```

#### Parameters
| Name                         | Type | Description                                                                                                                                                                                           | Options                                                                                                                                                              |
|------------------------------|------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| health_today                 | int  | Em geral você diria que sua saúde hoje é?                                                                                                                                                             | 1 = Excelente<br>2 = Muito Boa<br>3 = Boa<br>4 = Ruim<br>5 = Muito Ruim                                                                                              |
| body_pain                    | int  | Durante as últimas 4 semanas você sentiu alguma dor no corpo?                                                                                                                                         | 1 = Nenhuma<br>2 = Muito Leve<br>3 = Leve<br>4 = Moderada<br>5 = Grave<br>6 = Muito Grave                                                                            |
| pain_interferes_work         | int  | Durante as últimas 4 semanas, quanto a dor interferiu com seu trabalho normal (incluindo o trabalho dentro de casa)?                                                                                  | 1 = De maneira alguma<br>2 = Um pouco<br>3 = Moderadamente<br>4 = Bastante<br>5 = Extremamente                                                                       |
| activities_interference      | int  | Durante as últimas 4 semanas, quanto de seu tempo, a sua saúde física ou problemas emocionais interferiram com as suas atividades  (como caminhar, ir para academia,  visitar amigos, parentes, etc)? | 1 = Todo Tempo<br>2 = A maior parte do Tempo<br>3 = Alguma parte do Tempo<br>4 = Uma pequena parte do Tempo<br>5 = Nenhuma parte do Tempo                            |
| sick_more_other_people       | int  | Eu costumo adoecer um pouco mais facilmente que as outras pessoas?                                                                                                                                    | 1 = Definitivamente verdadeiro<br>2 = A maioria das vezes verdadeiro<br>3 = Nao sei<br>4 = A maiora das vezes falso<br>5 = Definitivamente falso                     |
| healthy_another_person       | int  | Eu sou tão saudável quanto qualquer pessoa que eu conheco?                                                                                                                                            | 1 = Definitivamente verdadeiro<br>2 = A maioria das vezes verdadeiro<br>3 = Nao sei<br>4 = A maiora das vezes falso<br>5 = Definitivamente falso                     |
| health_will_worse            | int  | Eu acho que a minha saúde vai piorar?                                                                                                                                                                 | 1 = Definitivamente verdadeiro<br>2 = A maioria das vezes verdadeiro<br>3 = Nao sei<br>4 = A maiora das vezes falso<br>5 = Definitivamente falso                     |
| excellent_health             | int  | Minha saúde é excelente?                                                                                                                                                                              | 1 = Definitivamente verdadeiro<br>2 = A maioria das vezes verdadeiro<br>3 = Nao sei<br>4 = A maiora das vezes falso<br>5 = Definitivamente falso                     |
| smoker                       | bool | Você é fumante?                                                                                                                                                                                       |                                                                                                                                                                      |
| smoker_how_long              | int  | Você já foi fumante? Se sim, por quanto tempo?                                                                                                                                                        |                                                                                                                                                                      |
| practice_physical_activities | int  | Você pratica alguma atividade física?                                                                                                                                                                 | 1 = Não<br>2 = Sim, 1 vez por semana<br>3 = Sim, de 2 há 3 vezes semana<br>4 = Sim, Mais de 3 vezes por semana                                                       |
| hypertensive                 | bool | Você é hipertenso?                                                                                                                                                                                    |                                                                                                                                                                      |
| medical_follow_up            | bool | Faz acompanhamento médico?                                                                                                                                                                            |                                                                                                                                                                      |
| diabetic                     | bool | Você é diabético?                                                                                                                                                                                     |                                                                                                                                                                      |
| thyroid_alteration           | int  | Você já foi diagnosticado com alteração de tireoide?                                                                                                                                                  | 1 = Sim, hipotireodismo<br>2 = Sim, hipertireoidismo<br>3 = Não, já fiz exames e não possuo alteração<br>4 = Nunca fiz exames                                        |
| cardiac                      | bool | Você tem algum problema cardíaco?                                                                                                                                                                     |                                                                                                                                                                      |
| heart_problems               | int  | Assinale abaixo as opções que você tem ou já teve                                                                                                                                                     | 1 = Arritmia cardiaca<br>2 = Marcapasso<br>3 = Stent<br>4 = Dor no peito<br>5 = Infarto<br>9 = Outros                                                                |
| other_heart_problems         | text | Se marcou Outros na pergunta de cima, informe qual.                                                                                                                                                   |                                                                                                                                                                      |
| blood_test_changes           | int  | Assinale abaixo as alterações que já foram identificadas em seus exames sanguíneos?                                                                                                                   | 1 = Colesterol<br>2 = Triglicérides<br>3 = Hormônios da Tireoide<br>4 = Enzimas Hepáticas<br>5 = Não foram identificadas alterações<br>6 = Nunca fiz exame de sangue |
| signs_symptoms               | int  | Você Já apresentou sinais e/ou sintomas de                                                                                                                                                            | 1 = Enxaqueca<br>2 = Labirintite<br>3 = Gastrite<br>9 = Outros                                                                                                       |
| covid_status                 | int  | Assinale a situação abaixo em que você se encaixa                                                                                                                                                     | 1 = Testei positivo pra COVID <br>2 = Testei negativo pra COVID<br>3 = Já fui vacinado<br>4 = Não fui vacinado                                                       |
| sleep_hours                  | int  | Quantas horas por dia você dorme?                                                                                                                                                                     | 1 = Menos de 6h<br>2 = De 6h a 8h<br>3 = Mais que 8h                                                                                            |
| notes                        | text | Você  tem mais algum dado sobre sua saúde que gostaria de nos informar?                                                                                                                               |                                                                                                                                                                      |