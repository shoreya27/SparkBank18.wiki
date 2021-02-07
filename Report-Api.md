# REPORT API

**DOWNLOAD EXCEL REPORT API**
* FilePath : customeraccount/analytics.py
* View Name : generate_report
* Manager can download excel for specific time period
* Report can be created for Single User or Multiple Users

**CURL**
# SPECIFIC USER IN TIMEFRAME
`curl --location --request GET 'http://127.0.0.1:8020/customer/report/' \`
`--header 'Content-Type: application/json' \`
`--data-raw '{`
    `"type":"multiple",`
    `"fromdt": "2021-02-06",`
    `"todt": "2021-02-06",`
    `"customers": [ "9716723882"]`
`}'`


# MULTIPLE USER IN TIMEFRAME
`curl --location --request GET 'http://127.0.0.1:8020/customer/report/' \`
`--header 'Content-Type: application/json' \`
`--data-raw '{`
    `"type":"multiple",`
    `"fromdt": "2021-02-06",`
    `"todt": "2021-02-06",`
    `"customers": [ "9716723882", "7000020000"]`
`}'`

