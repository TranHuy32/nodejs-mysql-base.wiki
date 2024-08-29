```
curl --location --request DELETE 'localhost:3001/v1/product' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6ImEwNjNlMTRlLTUyZDQtNGY4Yy04Mjc5LTM0MDlkZGU0YmZiOSIsInVzZXJuYW1lIjoiYWRtaW4iLCJuYW1lIjoiYWRtaW4iLCJyb2xlIjoiYWRtaW4iLCJjcmVhdGVkX2F0IjoiMjAyNC0wOC0xOFQwNToxNzo0MS4wMDBaIiwidXBkYXRlZF9hdCI6IjIwMjQtMDgtMThUMDU6MTc6NDEuMDAwWiIsImRlbGV0ZWRfYXQiOm51bGwsInNjaG9vbF9pZCI6bnVsbCwiaWF0IjoxNzI0OTEzMDEwLCJleHAiOjE3MzM1NTMwMTB9.v37xyPLq45wV9tlAzkKlGImlvup6oxtIReP5so7cu-g' \
--header 'Cookie: acanet_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6Nywicm9sZSI6eyJpZCI6MiwibmFtZSI6InVzZXIiLCJfX2VudGl0eSI6IlJvbGVFbnRpdHkifSwic2Vzc2lvbklkIjo5LCJpYXQiOjE3MjEwMTc3NzcsImV4cCI6MTgwNzQxNzc3N30.gM1-jdute6OTZE6O_ihrMegtlwODZyfu_Nk4GFAR7-Q' \
--data '{
    "id": "fd597976-b8f5-415f-a7e7-7ecbe284fef9"
}'
```
```
{
    "success": true,
    "status": 200,
    "message": "success",
    "data": {
        "id": "fd597976-b8f5-415f-a7e7-7ecbe284fef9",
        "name": "v1",
        "image_url": null,
        "unit": "g",
        "category_id": "7c10ff20-2e44-4f91-804e-7e31bb311a5d",
        "price": "20000.00",
        "created_at": "2024-08-25T14:46:14.000Z",
        "updated_at": "2024-08-25T14:46:14.000Z",
        "deleted_at": null
    }
}
```