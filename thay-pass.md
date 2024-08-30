```
curl --location --request PATCH '18.141.222.147:3001/v1/user' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjAxMGYzZDNiLWRlYTMtNDgyZi04NGRlLTE3MjhiNmMwYjE2YyIsInVzZXJuYW1lIjoidXNlcjEiLCJuYW1lIjoiYmluaCB1c2VyMSIsInJvbGUiOiJ1c2VyIiwiY3JlYXRlZF9hdCI6IjIwMjQtMDgtMThUMDc6MzI6MDEuMDAwWiIsInVwZGF0ZWRfYXQiOiIyMDI0LTA4LTI5VDA2OjM5OjEzLjAwMFoiLCJkZWxldGVkX2F0IjpudWxsLCJzY2hvb2xfaWQiOiI3YTJiZDJkMy1iMzZhLTQ5YTYtYjIyYS1lNWYwZWVhMjBkZGQiLCJzY2hvb2xOYW1lIjoiVEhQVCBzbyAyIiwiaWF0IjoxNzI0OTkyNzI0LCJleHAiOjE3MzM2MzI3MjR9.SZZpB5FSyQFaLl-HyPQmH17m1FEIsXBjC7W3q1rSTXU' \
--data '{
    "oldPassword": "12345678",
    "newPassword": "123456789"
}'
```
```
{
    "success": true,
    "status": 200,
    "message": "success",
    "data": {
        "id": "010f3d3b-dea3-482f-84de-1728b6c0b16c"
    }
}
```
