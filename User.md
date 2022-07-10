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
| isGameReady | boolean | game status |
| partnerCount | ` 1 or 2 ` | number of partners not include user itself |

EXAMPLE 
```
{ id: "4573782c-4e40-43c2-92b4-93d53adf8cb2" ,
name: "SITTICHOK OUAMSIRI", email: "tine@thistine.com",
year: 2, lifes: 5 ,
hints: [ "สวัสดี" , "นี่คือคำไบ้" ]
status: "filling hints",
isGameReady : false,
partnerCount : 1 }
```

#### fail
`401 unauthorized ` ( not logged in , year 3 - 4 )

***
### get event
ใช้ get paring code ของ user
#### URL
`GET /event`
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| location | string | event location |

EXAMPLE 
```
{ location : "lx building" }
```

#### fail
`401 unauthorized ` ( not logged in , year 3 - 4 )

***

### get code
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

### send code
ใช้ get paring code ของ user
#### URL
`POST /code`
#### request body
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| code | string | submit code |

EXAMPLE
```
{ code: "AX35YA" }
```
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| status | `paring_success` or `paring_fail` or `event` | code's types |
| event_next_hint? | `string` | hint for the next event location (nullable) |
| opened_hint? | `string`[] | hint opened from filling event code (nullable)|

EXAMPLE 
```
{ status : "paring_success" }
```
```
{ status : "event", event_next_hint: "lx", opened_hint:"นี่คือคำใบ้" }
```

#### fail
`401 unauthorized ` ( not logged in , year 3 - 4 )

`400 badrequest | code is not valid `

***

### get hints
ใช้ get คำใบ้ของสายรหัสเรา
#### URL
`GET /hints`

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| hints | {userId: `1` or `2`,hint:string,isShow:boolean}[] | list of hints |

EXAMPLE 
```
{hints:[{userId:1,hint:"ทดสอบ",isShow:true},
    {userId:2,hint:"ทดสอบ",isShow:true},
    {userId:1,hint:"ทดสอบ",isShow:true},
    {userId:2,hint:"ทดสอบ",isShow:true},
    {userId:1,hint:"ทดสอบ",isShow:true},
    {userId:2,hint:"ทดสอบ",isShow:true},
    {userId:1,hint:"ทดสอบ",isShow:true},
    {userId:2,hint:"ทดสอบ",isShow:true},
    {userId:1,hint:"ทดสอบ",isShow:true},
    {userId:2,hint:"ทดสอบ",isShow:true},
    {userId:1,hint:"คำไบ้ปลอม",isShow:false},
    {userId:2,hint:"คำไบ้ปลอม",isShow:false},
    {userId:1,hint:"คำไบ้ปลอม",isShow:false},
    {userId:2,hint:"คำไบ้ปลอม",isShow:false},
    {userId:1,hint:"คำไบ้ปลอม",isShow:false},
    {userId:2,hint:"คำไบ้ปลอม",isShow:false},
    {userId:1,hint:"คำไบ้ปลอม",isShow:false},
    {userId:1,hint:"คำไบ้ปลอม",isShow:false}]
}
```

#### fail
`401 unauthorized ` ( not logged in , year 3 - 4 )
***
### get partners 
ใช้ get สายรหัสของเรา ***ต้อง verify ก่อนว่าคนนั้นจบเกมหรือมีพี่รหัสแล้ว***
#### URL
`GET /partners`

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| partners | {userId: string,name,img?:{type:"Buffer",data:number[]} }[] | list of partners |

EXAMPLE 
```
{
partners: [{userId:"1",
            name: "SITTICHOK OUAMSIRI",
            img:{type:"Buffer", data: [100,123,23,243,23,243,55,...] }
          }]
}
```
#### fail
`401 unauthorized ` ( not logged in , year 3 - 4 )
`400 bad request ` ( not finished the game yet )
***

***
### open hint
ใช้เปิดคำไบ้โดยใช้ lifes 3 อัน
#### URL
`GET /openhint`

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| opened_hint | {userId: `1` or `2`,hint:string,isShow:boolean}[] | all hints included opned hints |

EXAMPLE 
```
{hints:[{userId:1,hint:"ทดสอบ",isShow:true},
    {userId:2,hint:"ทดสอบ",isShow:true},
    {userId:1,hint:"ทดสอบ",isShow:true},
    {userId:2,hint:"ทดสอบ",isShow:true},
    {userId:1,hint:"ทดสอบ",isShow:true},
    {userId:2,hint:"ทดสอบ",isShow:true},
    {userId:1,hint:"ทดสอบ",isShow:true},
    {userId:2,hint:"ทดสอบ",isShow:true},
    {userId:1,hint:"ทดสอบ",isShow:true},
    {userId:2,hint:"ทดสอบ",isShow:true},
    {userId:1,hint:"คำไบ้ปลอม",isShow:false},
    {userId:2,hint:"คำไบ้ปลอม",isShow:false},
    {userId:1,hint:"คำไบ้ปลอม",isShow:false},
    {userId:2,hint:"คำไบ้ปลอม",isShow:false},
    {userId:1,hint:"คำไบ้ปลอม",isShow:false},
    {userId:2,hint:"คำไบ้ปลอม",isShow:false},
    {userId:1,hint:"คำไบ้ปลอม",isShow:false},
    {userId:1,hint:"คำไบ้ปลอม",isShow:false}]
}
```

#### fail
`401 unauthorized ` ( not logged in , year 3 - 4 )
`400 bad request ` ( not enough lifes )
***