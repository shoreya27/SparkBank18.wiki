# ENQUIRY BY USER ABOUT ACCOUNT BALANCE

**GET ENQUIRY API**
* FilePath : customeraccount/views.py
* View Name: enquiry()
* Returns user account banlance and information

**CURL**
`curl --location --request GET 'http://127.0.0.1:8020/customer/enquiry/9716723882'`

**RESPONSE**
`{`
    `"AccountBalance": 64820,`
    `"AccountNumber": 4,`
    `"AccountHolderName": "shoreya",`
    `"result": "success",`
    `"status": 200`
`}`