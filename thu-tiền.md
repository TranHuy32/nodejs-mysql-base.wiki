```
curl --location --request PATCH 'localhost:3001/v1/order/pay/f1caf207-be0d-45f0-a63c-ebadfc8b75c2' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6ImEwNjNlMTRlLTUyZDQtNGY4Yy04Mjc5LTM0MDlkZGU0YmZiOSIsInVzZXJuYW1lIjoiYWRtaW4iLCJuYW1lIjoiYWRtaW4iLCJyb2xlIjoiYWRtaW4iLCJjcmVhdGVkX2F0IjoiMjAyNC0wOC0xOFQwNToxNzo0MS4wMDBaIiwidXBkYXRlZF9hdCI6IjIwMjQtMDgtMThUMDU6MTc6NDEuMDAwWiIsImRlbGV0ZWRfYXQiOm51bGwsInNjaG9vbF9pZCI6bnVsbCwiaWF0IjoxNzI0OTEzMDEwLCJleHAiOjE3MzM1NTMwMTB9.v37xyPLq45wV9tlAzkKlGImlvup6oxtIReP5so7cu-g' \
--header 'Cookie: acanet_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6Nywicm9sZSI6eyJpZCI6MiwibmFtZSI6InVzZXIiLCJfX2VudGl0eSI6IlJvbGVFbnRpdHkifSwic2Vzc2lvbklkIjo5LCJpYXQiOjE3MjEwMTc3NzcsImV4cCI6MTgwNzQxNzc3N30.gM1-jdute6OTZE6O_ihrMegtlwODZyfu_Nk4GFAR7-Q'
```
```
{
    "success": true,
    "status": 200,
    "message": "success",
    "data": {
        "id": "f7f3b014-0f3c-4a40-a9f1-bae4f2251d32",
        "user_id": "010f3d3b-dea3-482f-84de-1728b6c0b16c",
        "school_id": "7a2bd2d3-b36a-49a6-b22a-e5f0eea20ddd",
        "total_amount": "20000.00",
        "status": "completed",
        "pay_status": "completed",
        "created_at": "2024-09-23T04:12:52.000Z",
        "updated_at": "2024-08-29T07:21:00.994Z",
        "deleted_at": null
    }
}
```