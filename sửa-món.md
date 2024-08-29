```
curl --location --request PATCH 'localhost:3001/v1/product' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6ImEwNjNlMTRlLTUyZDQtNGY4Yy04Mjc5LTM0MDlkZGU0YmZiOSIsInVzZXJuYW1lIjoiYWRtaW4iLCJuYW1lIjoiYWRtaW4iLCJyb2xlIjoiYWRtaW4iLCJjcmVhdGVkX2F0IjoiMjAyNC0wOC0xOFQwNToxNzo0MS4wMDBaIiwidXBkYXRlZF9hdCI6IjIwMjQtMDgtMThUMDU6MTc6NDEuMDAwWiIsImRlbGV0ZWRfYXQiOm51bGwsInNjaG9vbF9pZCI6bnVsbCwiaWF0IjoxNzI0OTU0NDE4LCJleHAiOjE3MzM1OTQ0MTh9.dSasckCqBu7HY4HUgRWKILDJh_zzGcV_eJuF0wT2GHw' \
--form 'images=@"/C:/Users/huyvi/OneDrive/Pictures/coca-300ml-chai nhua.jpg"' \
--form 'name="tesst done"' \
--form 'price="30000"' \
--form 'productId="7ffaaf05-1767-4ef8-a2e4-26e309080bd4"'
```
```
{
    "success": true,
    "status": 200,
    "message": "success",
    "data": {
        "price": "30000"
    }
}
```