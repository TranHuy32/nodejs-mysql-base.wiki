```
curl --location --request PATCH 'localhost:3001/v1/category' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6ImEwNjNlMTRlLTUyZDQtNGY4Yy04Mjc5LTM0MDlkZGU0YmZiOSIsInVzZXJuYW1lIjoiYWRtaW4iLCJuYW1lIjoiYWRtaW4iLCJyb2xlIjoiYWRtaW4iLCJjcmVhdGVkX2F0IjoiMjAyNC0wOC0xOFQwNToxNzo0MS4wMDBaIiwidXBkYXRlZF9hdCI6IjIwMjQtMDgtMThUMDU6MTc6NDEuMDAwWiIsImRlbGV0ZWRfYXQiOm51bGwsInNjaG9vbF9pZCI6bnVsbCwiaWF0IjoxNzI0OTEzMDEwLCJleHAiOjE3MzM1NTMwMTB9.v37xyPLq45wV9tlAzkKlGImlvup6oxtIReP5so7cu-g' \
--header 'Cookie: acanet_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6Nywicm9sZSI6eyJpZCI6MiwibmFtZSI6InVzZXIiLCJfX2VudGl0eSI6IlJvbGVFbnRpdHkifSwic2Vzc2lvbklkIjo5LCJpYXQiOjE3MjEwMTc3NzcsImV4cCI6MTgwNzQxNzc3N30.gM1-jdute6OTZE6O_ihrMegtlwODZyfu_Nk4GFAR7-Q' \
--data '{   
    "id": "f99edccb-9d7a-4afd-9d43-0fb2cdb8351c",
    "name": "Bò test"   
}'
```
```
{
    "success": true,
    "status": 200,
    "message": "success",
    "data": {
        "id": "f99edccb-9d7a-4afd-9d43-0fb2cdb8351c",
        "name": "Bò test",
        "created_at": "2024-08-18T07:53:41.000Z",
        "updated_at": "2024-08-29T07:27:39.919Z",
        "deleted_at": null
    }
}
```