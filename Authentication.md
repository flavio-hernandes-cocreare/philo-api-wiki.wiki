Description of all routes related to user authentication.

**Table of Contents**

- [Authentication](#authentication)
- [Routes](#routes)
  - [Register](#register)
  - [Update](#update)
  - [Login](#login)
  - [Logout](#logout)
  - [Refresh](#refresh)
  - [Who am I](#who-am-i)
  - [Reset password](#reset-password)
    - [Request new password](#request-new-password)
    - [Setting new password](#setting-new-password)
  - [Validate e-mail](#validate-e-mail)
  - [Check e-mail code](#check-e-mail-code)
- [Password rules](#password-rules)

---

## Authentication

Every protected routes must be authenticated with the bearer token in request's header, available on the authentication route [Login](#login).

*Example:*

```text
Authorization: Bearer abc...
```

## Routes

### Register

*POST: `/api/auth/register`*

The password needs to follows the [password rules](#password-rules).

*Body:*

```json
{
	"name": "Flavio Hernandes Júnior",
	"email": "teste@teste.com.brs",
	"phone": 51985043753,
	"password": "Ab12345@",
	"password_confirm": "Ab12345@",
	"birthday": "1991-06-20",
	"gender": "M"
}
```

*Response:*

```json
{
	"data": {
		"id": 39,
		"name": "Flavio Hernandes Júnior",
		"email": "teste@teste.com.brs",
		"phone": 51985043753,
		"one_signal_id": null,
		"firebase_id": null,
		"birthday": "1991-06-20T00:00:00.000000Z",
		"gender": "Masculino",
		"created_at": "2022-01-12T22:28:20.000000Z",
		"updated_at": "2022-01-12T22:28:20.000000Z"
	}
}
```

### Update

*POST: `/api/auth/update`*

*The update action follow these rules:*

- Isn't possible to update the user's email

*Body:*

```json
{
    "phone": "1499901235",
    "name": "New Name User",
    "birthday": "1990-01-01",
    "gender": "M",
    "one_signal_id": "ABC-BCA-BCA",
    "firebase_id": "AAAAAAAA"
}
```

*Response:*

```json
{
    "data": {
        "id": 1,
        "name": "New User",
        "phone": "1499901235",
        "email": "newuser@philo.care",
        "one_signal_id": "ABC-BCA-BCA",
        "firebase_id": "AAAAAAAA"
        "created_at": "2021-08-04T09:18:10.000000Z",
    }
}
```

### Login

*POST: `/api/auth/login`*

*Body:*

```json
{
    "email": "user@philo.care",
    "password": "secret"
}
```

*Response:*

```json
{
    "data": {
        "access_token": "abc...",
        "token_type": "bearer",
        "user": {
            "name": "This User",
            "phone": "1499901234",
            "email": "user@philo.care",
        }
    }
}
```

### Logout

*POST: `/api/auth/logout`*

*Response:*

```json
{
    "data": {
        "message": "Successfully logged out"
    }
}
```

### Refresh

*POST: `/api/auth/refresh`*

*Response:*

```json
{
    "data": {
        "access_token": "abc...",
        "token_type": "bearer",
        "user": {
            "name": "This User",
            "phone": "1499901234",
            "email": "user@philo.care",
        }
    }
}
```

### Who am I

*POST: `/auth/whoami`*

*Response:*

```json
{
    "data": {
        "id": 1,
        "name": "New User",
        "phone": "1499901234",
        "email": "user@philo.care",
        "one_signal_id": "ABC-BCA-BCA",
        "firebase_id": "AAAAAAAA"
        "created_at": "2021-08-04T09:18:10.000000Z",
    }
}
```

### Reset password

Request to reset password, can be used to apply at the *"I forgot my password"* feature.

### Request new password

This action sends an email with a 40-digit alphanumeric token valid for 15 minutes. This token must be sended on the `set-new-password` request.

*NO-AUTH POST: `/api/auth/reset-password`*

*Body:*

```json
{
    "email": "user@philo.care"
}
```

*Response:*

```json
{
    "data": {
        "message": "If you entered a valid email, the instructions to reset your password were sent to that email."
    }
}
```

> NOTE: For security reasons any email entered will return a OK 200 status, even if the email does not exist.
>
> A *"success"* message is safer then *"user with those credentials was not found"*

### Setting new password

*NO-AUTH POST: `/api/auth/set-new-password`*

The new password needs to follows the [password rules](#password-rules).

*Body:*

```json
{
    "email": "newuser@philo.care",
    "token": "token",
    "password": "NewPassword1#",
    "password_confirm": "NewPassword1#"
}
```

*Response when  status 200:*

```json
{
    "data": {
        "message": "Your password has been updated!"
    }
}
```

*Response when  status 401:*

```json
{
    "data": {
        "message": "Invalid or expired token!"
    }
}
```

### Validate e-mail

*POST: `/api/auth/validate-email`*

*Body:*

```json
{
    "email": "user@philo.care",
    "token": "token"
}
```

*Response:*

```json
{
    "data": {
        "message": "User's email validated."
    }
}
```

### Check e-mail code

*POST: `/api/auth/check-email-code`*

*Body:*

```json
{
    "email": "user@philo.care",
    "token": "token"
}
```

*Response:*

```json
{
    "data": {
        "message": "User's email verified."
    }
}
```

## Password rules

- be at least 8 characters in length
- be up to 32 characters in length
- contain at least one lowercase letter
- contain at least one uppercase letter
- contain at least one digit
- contain at least one special character