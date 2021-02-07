# TRANSACTION APIS

**POST DEPOSIT API**
* FilePath :customeraccount/views.py
* Increment Balance in user account
* Notify User using Email

`curl --location --request POST 'http://127.0.0.1:8020/customer/deposit/' \`
`--header 'Content-Type: application/json' \`
`--data-raw '{`
    `"phone": "9716723882",`
    `"deposit_amount": 400`
`}'`

## RESPONSE
`{`
    `"result": "success",`
    `"status": 200`
`}`

**POST WITHDRAW API**
* FilePath :customeraccount/views.py
* Decrement Balance in user account only if there is sufficient fund available
* Notify User using Email

`curl --location --request POST 'http://127.0.0.1:8020/customer/withdraw/' \`
`--header 'Content-Type: application/json' \`
`--data-raw '{`
    `"phone": "9716723882",`
    `"withdraw_amount": 330`
`}'`

## RESPONSE
`{`
    `"result": "success",`
    `"status": 200`
`}`

