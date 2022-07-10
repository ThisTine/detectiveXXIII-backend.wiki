# Using for CRUD data.
**this path goes under /admin/*****

### init
#### URL
`GET /`
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| id | string | userId |
| name | string | name and surname |
| email | string | email |

EXAMPLE 
```
{ id: "4573782c-4e40-43c2-92b4-93d53adf8cb2" ,
name: "SITTICHOK OUAMSIRI", 
email: "tine@thistine.com"}
```

#### fail
`401 unauthorized ` ( not logged in , not admin )

***

### get user
#### URL
`GET /user` 
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| users | USERTYPE[] | list of all users

USERTYPE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| id | string | userId |
| name | string | name and surname |
| email | string | email |
| year | ` 1 or 2 ` | user's achademic year |
| lifes | `0 or 1 or 2 or 3 or 4 or 5 ` | remaining life(s) |
| status | `filling hints` or `waiting` or `playing` | player status |
| partnerCount | ` 1 or 2 ` | number of partners not include user itself |

EXAMPLE 
```
[{ id: "4573782c-4e40-43c2-92b4-93d53adf8cb2" ,
name: "SITTICHOK OUAMSIRI", email: "tine@thistine.com",
year: 2, lifes: 5 ,
status: "filling hints",
isGameReady : false,
partnerCount : 1 },...]
```

#### fail
`401 unauthorized ` ( not logged in , not admin )
***

### get codes
#### URL
`GET /codes` 
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| rooms | string[] | list of all rooms
| events | string[] | list of all event hints code

EXAMPLE 
```
{ rooms: ["ASD34","$%Esdf#"],
events : ["ADSW","ASD%%"] }
```

#### fail
`401 unauthorized ` ( not logged in , not admin )
***

### delete user
#### URL
`DELETE /user` 
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| id | string | user's id

EXAMPLE 
```
{ id: "4573782c-4e40-43c2-92b4-93d53adf8cb2"}
```

#### fail
`401 unauthorized ` ( not logged in , not admin )
***

### game config
#### URL
`DELETE /config` 
#### request body
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| isGameReady | boolean | game status |
| isEventReady | boolean | set game Event|

EXAMPLE
```
{ isGameReady: true, isEventReady: false }
```
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| isGameReady | boolean | game status |
| isEventReady | boolean | set game Event|

EXAMPLE 
```
{ isGameReady: true, isEventReady: false }
```

#### fail
`401 unauthorized ` ( not logged in , not admin )
***

### random event group
random user into group event
#### URL
`GET /event/random`
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| groups | {id:string,hints:{location:string,id:string}[] }[] | all event groups |

EXAMPLE 
```
{ groups: [{id:"ASdwasd",hints:[{id:"EFDXFE",location:"LX"}]}] }
```

***

### get Event groups
#### URL
`GET /eventgroup`
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| groups | {id:string,hints:{location:string,id:string}[] }[] | all event groups |

EXAMPLE 
```
{ groups: [{id:"ASdwasd",hints:[{id:"EFDXFE",location:"LX"}]}] }
```
***
 
### create event group
#### URL
`POST /eventgroup`
#### request body
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| hints | {id:string}[] | hint's ids from event hints id |
EXAMPLE
```
{ hints: [{id:"ASDW"},{id:"ASDV"},...]}
```
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| id | string | group's id |
| hints | {id:string,location:string}[] | hints from this group

EXAMPLE 
```
{id:"ASDWASDFASCDSVDESsdfds",
hints: [{id:"ASDWASDdc",location:"LX"},...] 
}
```

#### fail
`401 unauthorized ` ( not logged in , not admin )

***

### delete event group
#### URL
`DELETE /eventgroup`
#### request body
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| id | string | event id |

EXAMPLE
```
{ id: "Asdwasd" }
```
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| id | string | event id |

EXAMPLE 
```
{ id: "Asdwasd" }
```

#### fail
`401 unauthorized ` ( not logged in , not admin )

***

### put event hints to event group
#### URL
`PUT /eventgroup`
#### request body
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| hints | {id:string}[] | hint's ids from event hints id |
EXAMPLE
```
{ hints: [{id:"ASDW"},{id:"ASDV"},...]}
```
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| id | string | group's id |
| hints | {id:string,location:string}[] | hints from this group

EXAMPLE 
```
{id:"ASDWASDFASCDSVDESsdfds",
hints: [{id:"ASDWASDdc",location:"LX"},...] 
}
```

#### fail
`401 unauthorized ` ( not logged in , not admin )

***

### get event hints
#### URL
`GET /event/hint`

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| hints | {id:string,location:string}[] | all hints |

EXAMPLE 
```
{ hints : [{id:"asdwasd",location:"LX"}]}
```

#### fail
`401 unauthorized ` ( not logged in , not admin )

***


### delete event hints
#### URL
`DELETE /event/hint`
#### request body
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| id | string | event id |

EXAMPLE
```
{ id: "Asdwasd" }
```
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| id | string | event id |

EXAMPLE 
```
{ id: "Asdwasd" }
```

#### fail
`401 unauthorized ` ( not logged in , not admin )
***

### create event hints
#### URL
`POST /event/hint`
#### request body
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| location | string | location

EXAMPLE
```
{ location: "LX" }
```
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| id | string | event id |
| location | string | event location |

EXAMPLE 
```
{ id: "Asdwasd", location: "LX" }
```

#### fail
`401 unauthorized ` ( not logged in , not admin )

***


### edit event hints
#### URL
`PUT /event/hint`
#### request body
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| id | string | hint id |
| location | string | new location |

EXAMPLE
```
{ id: "Adswasd", location: "LX" }
```
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| id | string | event id |
| location | string | event location |

EXAMPLE 
```
{ id: "Asdwasd", location: "LX" }
```

#### fail
`401 unauthorized ` ( not logged in , not admin )