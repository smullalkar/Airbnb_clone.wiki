## Register

POST URL - /user/register
PARAMS

`{`
  `"firstname": "Shabaz",`
  `"lastname": "Mullalkar",`
  `"email": "hello@shabaz.com"`
  `"password": "secret",`
  `"mobile": "8123332662",`
  `"dob": "1994:04:04"`
`}`

### RESPONSE
Success (Status Code - 200)

`{`
  `"error": False,`
  `"message": "User registered successfully"`
`}`

Failure (Status Code - 200)

`{`
  `"error": true,`
  `"message": "Registration failed, user already exists"`
`}`

## Login

POST URL - /user/login
PARAMS

`{`
  `"email": "smullalkar@gmail.com",`
  `"password": "secret"`
`}`

### RESPONSE
Success (Status Code - 200)

`{`
  `"error": false,`
  `"token": "cc4a5ce1b3df48aec5d22d1f16b894a0b894eccc",`
  `"message": "Logged in successfully!"`
`}`

Failure (Status Code - 401)

`{`
  `"error": true,`
  `"message": "Invalid login creadentials"`
`}`
