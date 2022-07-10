## Admin Routes

### Auth
`/admin/init` `get`
> success: { email: string, username: string}

## admin
`/admin/user` `delete`
> body : { userid: string}

> success : { userid: string}

`/admin/config` `post`
> body : { isRegister:boolean, isEvent:boolean }
> success : { isRegister:boolean, isEvent:boolean }

`/admin/event/location `get`
> success : { id: string, location: string }
> body

`/admin/event/group` `get`
> success : { groupId: string, groupHints: {id:string,name:string}[], groupUser: {id:string,username:string}[] }[]

`/admin/event/group` `delete`
> body : { groupId: string}
> success : { groupId: string}

`/admin/event/random` `post`
> success : { groupId: string, groupHints: {id:string,name:string}[], groupUser: {id:string,username:string}[] }[]
