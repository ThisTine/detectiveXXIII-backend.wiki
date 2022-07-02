## Admin Routes

### Auth
`/admin/auth/register` `post`
> body : { token: String, email: String, password: String }

> success: { email: String } cookie: adminToken(httpOnly)

`/admin/auth/login` `post`
> body : { email: String, password: String }

> success: { email: String }

`/admin/auth/init` 
> success: { email: String }

