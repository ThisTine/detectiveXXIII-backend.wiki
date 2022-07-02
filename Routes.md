# Welcome to the detectivexii-backend wiki!

## Routes

### Auth
`/auth/login` `post`
> success : cookie token (httponly)

***

### User
`/user/init` `get`
> success : { id: String, username: String, email: String, hints: [], isPlayable: boolean, image: String, 
ingame:{partnercount: number, partnerinfo?:{username: String, image: String}[] } }

`/user/createhints` `post`
> body : { hints : String[] }
> success : {hits: String[] }

`/user/insertcode` `post`
> body : { code : String }
> success : { type: "paring" | "hint", status: boolean, message: String, partnerInfo?: {username:String,image:String} }

`/user/getpartnerhints` `get`
> succss : { String: {fakeUserId: String,hint: String}

`/user/getparingcode` `get`
> success : { code: String, expried: DateTime}