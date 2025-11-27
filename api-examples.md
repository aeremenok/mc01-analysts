## Примеры использования API

### 1. Получение списка пользователей
```
GET /api/v1/users?page=1&limit=20&role_filter=admin
Authorization: Bearer {{token}}

Response:
{
  "users": [
    {
      "id": "123e4567-e89b-12d3-a456-426614174000",
      "username": "johndoe",
      "email": "john.doe@example.com",
      "full_name": "John Doe",
      "role": "admin",
      "created_at": "2025-01-01T00:00:00Z",
      "updated_at": "2025-01-01T00:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 10
  }
}
```

### 2. Создание нового пользователя
```
POST /api/v1/users
Authorization: Bearer {{token}}
Content-Type: application/json

{
  "username": "janedoe",
  "email": "jane.doe@example.com",
  "full_name": "Jane Doe",
  "role": "user"
}

Response:
{
  "id": "123e4567-e89b-12d3-a456-426614174001",
  "username": "janedoe",
  "email": "jane.doe@example.com",
  "full_name": "Jane Doe",
  "role": "user",
  "created_at": "2025-01-01T00:00:00Z",
  "updated_at": "2025-01-01T00:00:00Z"
}
```

### 3. Получение дашборда по ID
```
GET /api/v1/dashboards/123e4567-e89b-12d3-a456-426614174002
Authorization: Bearer {{token}}

Response:
{
  "id": "123e4567-e89b-12d3-a456-426614174002",
  "name": "City Metrics",
  "description": "Dashboard for city metrics",
  "owner_id": "123e4567-e89b-12d3-a456-426614174000",
  "created_at": "2025-01-01T00:00:00Z",
  "updated_at": "2025-01-01T00:00:00Z"
}
```

### 4. Обновление подписки
```
PUT /api/v1/subscriptions/123e4567-e89b-12d3-a456-426614174004
Authorization: Bearer {{token}}
Content-Type: application/json

{
  "name": "Updated Traffic Data"
}

Response:
{
  "id": "123e4567-e89b-12d3-a456-426614174004",
  "name": "Updated Traffic Data",
  "topic_id": "123e4567-e89b-12d3-a456-426614174005",
  "admin_id": "123e4567-e89b-12d3-a456-426614174000",
  "created_at": "2025-01-01T00:00:00Z",
  "updated_at": "2025-01-01T00:01:00Z"
}
```

### 5. Экспорт данных в CSV
```
POST /api/v1/data/exports
Authorization: Bearer {{token}}
Content-Type: application/json

{
  "object_type": "city_object",
  "filters": {
    "type": "park"
  }
}

Response:
{
  "file_url": "https://storage.example.com/exports/123e4567-e89b-12d3-a456-426614174009.csv",
  "size": 1024,
  "created_at": "2025-01-01T00:00:00Z"
}
```

### 6. Удаление объекта города
```
DELETE /api/v1/city-objects/123e4567-e89b-12d3-a456-426614174007
Authorization: Bearer {{token}}

Response:
{
  "deleted": true
}
```

### 7. Ошибка при создании пользователя с дублирующимся именем
```
POST /api/v1/users
Authorization: Bearer {{token}}
Content-Type: application/json

{
  "username": "johndoe",
  "email": "duplicate@example.com",
  "full_name": "Duplicate User",
  "role": "user"
}

Response:
{
  "code": "DUPLICATE_USER",
  "message": "User with this username already exists"
}