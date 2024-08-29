```
curl --location 'localhost:3001/v1/order/revenue?year=2024' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6ImEwNjNlMTRlLTUyZDQtNGY4Yy04Mjc5LTM0MDlkZGU0YmZiOSIsInVzZXJuYW1lIjoiYWRtaW4iLCJuYW1lIjoiYWRtaW4iLCJyb2xlIjoiYWRtaW4iLCJjcmVhdGVkX2F0IjoiMjAyNC0wOC0xOFQwNToxNzo0MS4wMDBaIiwidXBkYXRlZF9hdCI6IjIwMjQtMDgtMThUMDU6MTc6NDEuMDAwWiIsImRlbGV0ZWRfYXQiOm51bGwsInNjaG9vbF9pZCI6bnVsbCwiaWF0IjoxNzI0OTEzMDEwLCJleHAiOjE3MzM1NTMwMTB9.v37xyPLq45wV9tlAzkKlGImlvup6oxtIReP5so7cu-g' \
--header 'Cookie: acanet_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6Nywicm9sZSI6eyJpZCI6MiwibmFtZSI6InVzZXIiLCJfX2VudGl0eSI6IlJvbGVFbnRpdHkifSwic2Vzc2lvbklkIjo5LCJpYXQiOjE3MjEwMTc3NzcsImV4cCI6MTgwNzQxNzc3N30.gM1-jdute6OTZE6O_ihrMegtlwODZyfu_Nk4GFAR7-Q'
```
```
{
    "success": true,
    "status": 200,
    "message": "success",
    "data": {
        "revenues": [
            {
                "month": "Tháng 1",
                "revenue": 0
            },
            {
                "month": "Tháng 2",
                "revenue": 0
            },
            {
                "month": "Tháng 3",
                "revenue": 0
            },
            {
                "month": "Tháng 4",
                "revenue": 0
            },
            {
                "month": "Tháng 5",
                "revenue": 0
            },
            {
                "month": "Tháng 6",
                "revenue": 0
            },
            {
                "month": "Tháng 7",
                "revenue": 195800
            },
            {
                "month": "Tháng 8",
                "revenue": 6820000
            },
            {
                "month": "Tháng 9",
                "revenue": 240000
            },
            {
                "month": "Tháng 10",
                "revenue": 0
            },
            {
                "month": "Tháng 11",
                "revenue": 0
            },
            {
                "month": "Tháng 12",
                "revenue": 0
            }
        ]
    }
}
```