```
curl --location 'localhost:3001/v1/order/statistical?startDate=1693292512000&endDate=1724914912000' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6ImEwNjNlMTRlLTUyZDQtNGY4Yy04Mjc5LTM0MDlkZGU0YmZiOSIsInVzZXJuYW1lIjoiYWRtaW4iLCJuYW1lIjoiYWRtaW4iLCJyb2xlIjoiYWRtaW4iLCJjcmVhdGVkX2F0IjoiMjAyNC0wOC0xOFQwNToxNzo0MS4wMDBaIiwidXBkYXRlZF9hdCI6IjIwMjQtMDgtMThUMDU6MTc6NDEuMDAwWiIsImRlbGV0ZWRfYXQiOm51bGwsInNjaG9vbF9pZCI6bnVsbCwiaWF0IjoxNzI0OTEzMDEwLCJleHAiOjE3MzM1NTMwMTB9.v37xyPLq45wV9tlAzkKlGImlvup6oxtIReP5so7cu-g' \
--header 'Cookie: acanet_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6Nywicm9sZSI6eyJpZCI6MiwibmFtZSI6InVzZXIiLCJfX2VudGl0eSI6IlJvbGVFbnRpdHkifSwic2Vzc2lvbklkIjo5LCJpYXQiOjE3MjEwMTc3NzcsImV4cCI6MTgwNzQxNzc3N30.gM1-jdute6OTZE6O_ihrMegtlwODZyfu_Nk4GFAR7-Q'
```
```
{
    "success": true,
    "status": 200,
    "message": "success",
    "data": {
        "products": [
            {
                "id": "5b804394-5146-4ce5-aaa4-963e608c6cbd",
                "name": "Cá rô phi",
                "price": "21000.00",
                "totalQuantity": 2,
                "totalPrice": 42000
            },
            {
                "id": "325cabc4-ee80-4f1e-af3f-859e7879bcc9",
                "name": "Mông bò",
                "price": "260000.00",
                "totalQuantity": 3.5,
                "totalPrice": 910000
            },
            {
                "id": "3f0de605-34e4-4738-9328-596228901e40",
                "name": "sprite",
                "price": "10000.00",
                "totalQuantity": 19,
                "totalPrice": 190000
            },
            {
                "id": "a70648ee-b538-45d1-9323-d61a11d88cff",
                "name": "coca",
                "price": "10000.00",
                "totalQuantity": 6,
                "totalPrice": 60000
            },
            {
                "id": "824a1bfc-0738-4c94-91cb-7c53b1a1e9a2",
                "name": "pepsi",
                "price": "10000.00",
                "totalQuantity": 2,
                "totalPrice": 20000
            },
            {
                "id": "2828d966-b30c-4ec8-b862-49001af8e901",
                "name": "Cá tra",
                "price": "20000.00",
                "totalQuantity": 1,
                "totalPrice": 20000
            },
            {
                "id": "d9e5831b-c962-4bc3-be35-ec16aacfdfd2",
                "name": "Thăn vai bò",
                "price": "320000.00",
                "totalQuantity": 1,
                "totalPrice": 320000
            },
            {
                "id": "355b2371-c6b4-4f38-8b4b-8f98a74bf187",
                "name": "Đùi gà",
                "price": "120000.00",
                "totalQuantity": 1,
                "totalPrice": 120000
            },
            {
                "id": "0a1d4248-b9b6-4102-b5f0-eb5c28916f18",
                "name": "Cánh gà",
                "price": "110000.00",
                "totalQuantity": 1,
                "totalPrice": 110000
            },
            {
                "id": "e02fd092-a038-4af0-884a-ce66813a4933",
                "name": "Trà vải",
                "price": "10000.00",
                "totalQuantity": 1,
                "totalPrice": 10000
            },
            {
                "id": "7150c7d9-1790-4f6d-bdee-e4ba65c96e44",
                "name": "Cá trê",
                "price": "47000.00",
                "totalQuantity": 1,
                "totalPrice": 47000
            },
            {
                "id": "3b7cdfc2-e624-42ab-bd3b-e1d6908663f2",
                "name": "Sting",
                "price": "10000.00",
                "totalQuantity": 2,
                "totalPrice": 20000
            },
            {
                "id": "02811795-f930-4df3-b420-fa27868ebb3c",
                "name": "Cá điêu hồng",
                "price": "31000.00",
                "totalQuantity": 2.8,
                "totalPrice": 86800
            },
            {
                "id": "3c4240cc-189a-490f-b824-9f4e5605eb3b",
                "name": "Ba chỉ bò",
                "price": "240000.00",
                "totalQuantity": 1,
                "totalPrice": 240000
            },
            {
                "id": "13917be5-2d8f-4423-aa59-6056d5ede7dd",
                "name": "Thăn bò",
                "price": "280000.00",
                "totalQuantity": 1,
                "totalPrice": 280000
            },
            {
                "id": "d68eb3c1-6a72-42e2-aaa3-95c53a043c46",
                "name": "Bắp bò",
                "price": "280000.00",
                "totalQuantity": 13.5,
                "totalPrice": 3780000
            },
            {
                "id": "91be897c-cb49-4e17-839e-af72a26f40e0",
                "name": "Trà Fuze",
                "price": "10000.00",
                "totalQuantity": 1,
                "totalPrice": 10000
            }
        ]
    }
}
```