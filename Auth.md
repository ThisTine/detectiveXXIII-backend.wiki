# Using for application authentication.
**this path goes under /auth/*****

### auth
ใช้สำหรับการ login ผ่าน microsoft
#### URL
`GET /` 
#### success
`redirected to frontend's home `
#### fail
`redirected to callback error `

***

### logout
ใช้สำหรับการ logout ออกจาก app
#### URL
`GET /logout` 
#### success
` {status: "success"} `
#### fail
` 500 sever failed `

