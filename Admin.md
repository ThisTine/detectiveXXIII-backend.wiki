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

## admin
`/admin/user` `delete`
> body : { userid: String }

> success : { userid: String}

`/admin/config` `post`
> body : { defaultYear: int, isRegister }

> body : { defaultYear: int, isRegister }

`/admin/event/group` `get`
> success : { groupId: String, groupHints: {id:String,name:String}[], groupUser: {id:String,username:String}[] }[]

`/admin/event/group` `delete`
> body : { groupId: String}[]

> success : { groupId: String, groupHints: {id:String,name:String}[], groupUser: {id:String,username:String}[] }[]

`/admin/event/random` `post`
> success : { groupId: String, groupHints: {id:String,name:String}[], groupUser: {id:String,username:String}[] }[]
