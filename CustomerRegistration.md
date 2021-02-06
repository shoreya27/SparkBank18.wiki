# **CUSTOMER REGISTRATION**

_FilePath:customeraccount/CustomerRegistrationInterface_

### POST API
**customer registration** 

``curl --location --request POST 'http://127.0.0.1:8020/customer/register/' \`
`--header 'Content-Type: application/json' \`
`--data-raw '{`
    `"firstname": "shoreya",`
    `"lastname": "gupta",`
    `"age" : "24",`
    `"gender" : "male",`
    `"phone": "9716723882",`
    `"email":"gupta.shoreya2707@gmail.com",`
    `"city":"Delhi",`
    `"pincode":"201011"`

`}'``
**RESPONSE:**

`{`
    `"account_details": {`
        `"accountno": 4,`
        `"customer": {`
            `"uniquecustomerid": 4,`
            `"firstname": "shoreya",`
            `"lastname": "gupta",`
            `"age": "24",`
            `"gender": "male",`
            `"phone": "9716723882",`
            `"email": "gupta.shoreya2707@gmail.com",`
            `"city": "Delhi",`
            `"pincode": "201011",`
            `"joining": "2021-02-06T18:09:08.039Z"`
        `},`
        `"balance": 0,`
        `"createdon": "2021-02-06T18:09:08.048Z",`
        `"lastmodified": "2021-02-06T18:09:08.048Z"`
    `},`
    `"result": "success",`
    `"status": 200`
`}`


# GET API

`curl --location --request GET 'http://127.0.0.1:8020/customer/register/?phone=9716723882'`

### RESPONSE
`{`
    `"data": {`
        `"uniquecustomerid": 4,`
        `"firstname": "shoreya",`
        `"lastname": "gupta",`
        `"age": 24,`
        `"gender": "male",`
        `"phone": "9716723882",`
        `"email": "gupta.shoreya2707@gmail.com",`
        `"city": "Delhi",`
        `"pincode": "201011",`
        `"joining": "2021-02-06T18:09:08.039Z"`
    `},`
    `"result": "success",`
    `"status": 200`
`}`