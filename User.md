# Using for getting user's data.
**this path goes under /user/*****


***

### init
ใช้ get ข้อมูล user ทุกครั้งที่มีการใช้งาน application
#### URL
`GET /` 
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| id | string | userId |
| name | string | name and surname |
| email | string | email |
| year | ` 1 or 2 ` | user's achademic year |
| lifes | `0 or 1 or 2 or 3 or 4 or 5 ` | remaining life(s) |
| hints | `{ id : string, text: string }[]` | user's hints |
| status | `filling hints` or `waiting` or `playing` | player status |

EXAMPLE 
```
{ id: "4573782c-4e40-43c2-92b4-93d53adf8cb2" ,
name: "SITTICHOK OUAMSIRI", email: "tine@thistine.com",
year: 2, lifes: 5 ,
hints: [ "สวัสดี" , "นี่คือคำไบ้" ]
status: "filling hints" }
```

#### fail
`401 unauthorized ` ( not logged in , year 3 - 4 )

***

### code
ใช้ get paring code ของ user
#### URL
`GET /code`
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| code | string | paring in nanoid |
| created | Date | created date time of this code |
| end | Date | expired time for this code |

EXAMPLE 
```
{ code: "AX35YA"
created: DatetimeObject, 
end: DatetimeObject}
```

#### fail
`401 unauthorized ` ( not logged in , year 3 - 4 )

***