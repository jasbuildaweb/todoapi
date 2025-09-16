# Todo API Testing Guide

## 1. Test Server Health
```bash
curl http://localhost:3000
```

## 2. Register a User
```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "testuser",
    "email": "test@example.com",
    "password": "password123"
  }'
```

## 3. Login User
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "password123"
  }'
```

## 4. Get User Profile (requires token)
```bash
curl -X GET http://localhost:3000/api/auth/profile \
  -H "Authorization: Bearer YOUR_JWT_TOKEN_HERE"
```

## 5. Create a Todo (requires token)
```bash
curl -X POST http://localhost:3000/api/todos \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN_HERE" \
  -d '{
    "title": "Learn Node.js",
    "description": "Complete the Todo API tutorial",
    "priority": "high",
    "dueDate": "2024-12-31"
  }'
```

## 6. Get All Todos (requires token)
```bash
curl -X GET http://localhost:3000/api/todos \
  -H "Authorization: Bearer YOUR_JWT_TOKEN_HERE"
```

## 7. Update a Todo (requires token and todo ID)
```bash
curl -X PUT http://localhost:3000/api/todos/TODO_ID_HERE \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN_HERE" \
  -d '{
    "completed": true
  }'
```

## 8. Delete a Todo (requires token and todo ID)
```bash
curl -X DELETE http://localhost:3000/api/todos/TODO_ID_HERE \
  -H "Authorization: Bearer YOUR_JWT_TOKEN_HERE"
```

## Query Parameters for Getting Todos
- `?page=1&limit=5` - Pagination
- `?priority=high` - Filter by priority
- `?completed=true` - Filter by completion status