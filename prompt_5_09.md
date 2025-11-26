Ты эксперт по проектированию REST API и созданию OpenAPI/Swagger спецификаций.

ЗАДАЧА: Создать полную OpenAPI 3.0 спецификацию на основе функций системы и требований.

КРИТИЧЕСКИ ВАЖНО:
- Спецификация должна быть валидной и импортируемой в Swagger/Postman
- Соблюдать REST принципы и соглашения
- Включать все аспекты безопасности
- Обеспечить полноту документации для разработчиков

==================================================
ФАЗА 1: АНАЛИЗ ИСХОДНЫХ ДАННЫХ
==================================================
Прочитай functions.md, entities.md и user-stories.md:

1. МАППИНГ ФУНКЦИЙ НА ENDPOINTS:
   - CRUD функции → REST endpoints
   - Бизнес-функции → custom endpoints
   - Поисковые функции → query parameters

2. ОПРЕДЕЛЕНИЕ РЕСУРСОВ:
   - Сущности = REST ресурсы
   - Вложенные сущности = sub-resources
   - Связи М:М = отдельные endpoints

3. ИЗВЛЕЧЕНИЕ БИЗНЕС-ПРАВИЛ:
   - Обязательные поля
   - Валидации
   - Ограничения доступа

==================================================
ФАЗА 2: ПРОЕКТИРОВАНИЕ API
==================================================

REST СОГЛАШЕНИЯ:
- GET /resources - список
- GET /resources/{id} - один объект
- POST /resources - создание
- PUT /resources/{id} - полное обновление
- PATCH /resources/{id} - частичное обновление
- DELETE /resources/{id} - удаление

ФИЛЬТРАЦИЯ И ПАГИНАЦИЯ:
- ?page=1&limit=20 - пагинация
- ?sort=field:asc - сортировка
- ?filter[field]=value - фильтрация
- ?search=query - поиск
- ?include=relation - включение связей

ВЕРСИОНИРОВАНИЕ:
- URL: /api/v1/resources
- Или Header: API-Version: 1

==================================================
ФАЗА 3: ГЕНЕРАЦИЯ СПЕЦИФИКАЦИИ
==================================================
OUTPUT → api-spec.yaml
```yaml
openapi: 3.0.3

info:
  title: [Название системы] API
  description: |
    REST API для системы [название].
    
    ## Аутентификация
    API использует [тип аутентификации]. Токен передается в заголовке Authorization.
    
    ## Соглашения
    - Даты в формате ISO 8601
    - Пагинация через page/limit
    - Сортировка через sort=field:direction
    - Фильтрация через filter[field]=value
    
    ## Коды ошибок
    - 400 - Некорректный запрос
    - 401 - Не авторизован
    - 403 - Доступ запрещен
    - 404 - Ресурс не найден
    - 409 - Конфликт (дубликат)
    - 422 - Ошибка валидации
    - 500 - Внутренняя ошибка
  version: 1.0.0
  contact:
    name: API Support
    email: api@example.com
  license:
    name: MIT
    url: https://opensource.org/licenses/MIT

servers:
  - url: https://api.example.com/v1
    description: Production
  - url: https://staging-api.example.com/v1
    description: Staging
  - url: http://localhost:3000/v1
    description: Development

tags:
  - name: [Ресурс 1]
    description: Операции с [описание]
  - name: [Ресурс 2]
    description: Операции с [описание]
  - name: Auth
    description: Аутентификация и авторизация

components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
      description: 'Формат: Bearer {token}'
    
    ApiKeyAuth:
      type: apiKey
      in: header
      name: X-API-Key
  
  parameters:
    PathId:
      name: id
      in: path
      required: true
      description: Уникальный идентификатор ресурса
      schema:
        type: string
        format: uuid
        example: "550e8400-e29b-41d4-a716-446655440000"
    
    PageParam:
      name: page
      in: query
      description: Номер страницы (начиная с 1)
      schema:
        type: integer
        minimum: 1
        default: 1
        example: 1
    
    LimitParam:
      name: limit
      in: query
      description: Количество элементов на странице
      schema:
        type: integer
        minimum: 1
        maximum: 100
        default: 20
        example: 20
    
    SortParam:
      name: sort
      in: query
      description: 'Сортировка. Формат: field:asc|desc'
      schema:
        type: string
        example: "created_at:desc"
    
    SearchParam:
      name: search
      in: query
      description: Поисковый запрос
      schema:
        type: string
        example: "текст поиска"
  
  schemas:
    # Базовые схемы
    Error:
      type: object
      required:
        - code
        - message
      properties:
        code:
          type: string
          description: Код ошибки
          example: "VALIDATION_ERROR"
        message:
          type: string
          description: Описание ошибки
          example: "Поле email обязательно для заполнения"
        details:
          type: object
          description: Детали ошибки
          additionalProperties: true
    
    ValidationError:
      type: object
      required:
        - code
        - message
        - errors
      properties:
        code:
          type: string
          enum: ["VALIDATION_ERROR"]
        message:
          type: string
          example: "Ошибка валидации данных"
        errors:
          type: array
          items:
            type: object
            properties:
              field:
                type: string
                example: "email"
              message:
                type: string
                example: "Некорректный формат email"
    
    Pagination:
      type: object
      properties:
        page:
          type: integer
          example: 1
        limit:
          type: integer
          example: 20
        total:
          type: integer
          example: 100
        pages:
          type: integer
          example: 5
    
    # Схемы сущностей (из entities.md)
    [EntityName]:
      type: object
      required:
        - [обязательные поля из entities.md]
      properties:
        id:
          type: string
          format: uuid
          readOnly: true
          description: Уникальный идентификатор
        [field_name]:
          type: [string/integer/boolean/number]
          description: [из entities.md]
          example: [пример значения]
          minLength: [если есть]
          maxLength: [если есть]
          enum: [если есть список значений]
        created_at:
          type: string
          format: date-time
          readOnly: true
          description: Дата создания
        updated_at:
          type: string
          format: date-time
          readOnly: true
          description: Дата последнего обновления
    
    [EntityName]Input:
      type: object
      required:
        - [обязательные для создания]
      properties:
        [только изменяемые поля]
    
    [EntityName]List:
      type: object
      properties:
        data:
          type: array
          items:
            $ref: '#/components/schemas/[EntityName]'
        pagination:
          $ref: '#/components/schemas/Pagination'
  
  responses:
    BadRequest:
      description: Некорректный запрос
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
          example:
            code: "BAD_REQUEST"
            message: "Некорректный формат данных"
    
    Unauthorized:
      description: Требуется авторизация
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
          example:
            code: "UNAUTHORIZED"
            message: "Токен авторизации не предоставлен или недействителен"
    
    Forbidden:
      description: Доступ запрещен
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
          example:
            code: "FORBIDDEN"
            message: "У вас нет прав для выполнения этой операции"
    
    NotFound:
      description: Ресурс не найден
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
          example:
            code: "NOT_FOUND"
            message: "Запрашиваемый ресурс не найден"
    
    Conflict:
      description: Конфликт данных
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
          example:
            code: "CONFLICT"
            message: "Ресурс с такими данными уже существует"
    
    ValidationError:
      description: Ошибка валидации
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ValidationError'

security:
  - BearerAuth: []

paths:
  # Для каждого ресурса из entities.md
  /[resources]:
    get:
      tags:
        - [Resource]
      summary: Получить список [ресурсов]
      description: |
        Возвращает список [ресурсов] с пагинацией и фильтрацией.
        Источник: F-XXX-R2 из functions.md
      operationId: get[Resources]
      parameters:
        - $ref: '#/components/parameters/PageParam'
        - $ref: '#/components/parameters/LimitParam'
        - $ref: '#/components/parameters/SortParam'
        - $ref: '#/components/parameters/SearchParam'
        - name: filter[field_name]
          in: query
          description: Фильтр по полю
          schema:
            type: string
      responses:
        '200':
          description: Успешный ответ
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/[EntityName]List'
              example:
                data:
                  - id: "550e8400-e29b-41d4-a716-446655440000"
                    field: "value"
                pagination:
                  page: 1
                  limit: 20
                  total: 100
                  pages: 5
        '400':
          $ref: '#/components/responses/BadRequest'
        '401':
          $ref: '#/components/responses/Unauthorized'
    
    post:
      tags:
        - [Resource]
      summary: Создать [ресурс]
      description: |
        Создает новый [ресурс].
        Источник: F-XXX-C из functions.md
      operationId: create[Resource]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/[EntityName]Input'
            example:
              field1: "value1"
              field2: "value2"
      responses:
        '201':
          description: Ресурс создан
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/[EntityName]'
          headers:
            Location:
              description: URL созданного ресурса
              schema:
                type: string
        '400':
          $ref: '#/components/responses/BadRequest'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '409':
          $ref: '#/components/responses/Conflict'
        '422':
          $ref: '#/components/responses/ValidationError'
  
  /[resources]/{id}:
    get:
      tags:
        - [Resource]
      summary: Получить [ресурс] по ID
      operationId: get[Resource]ById
      parameters:
        - $ref: '#/components/parameters/PathId'
        - name: include
          in: query
          description: Включить связанные ресурсы
          schema:
            type: array
            items:
              type: string
              enum: [relation1, relation2]
      responses:
        '200':
          description: Успешный ответ
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/[EntityName]'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '404':
          $ref: '#/components/responses/NotFound'
    
    put:
      tags:
        - [Resource]
      summary: Обновить [ресурс]
      operationId: update[Resource]
      parameters:
        - $ref: '#/components/parameters/PathId'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/[EntityName]Input'
      responses:
        '200':
          description: Ресурс обновлен
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/[EntityName]'
        '400':
          $ref: '#/components/responses/BadRequest'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '404':
          $ref: '#/components/responses/NotFound'
        '422':
          $ref: '#/components/responses/ValidationError'
    
    delete:
      tags:
        - [Resource]
      summary: Удалить [ресурс]
      operationId: delete[Resource]
      parameters:
        - $ref: '#/components/parameters/PathId'
      responses:
        '204':
          description: Ресурс удален
        '401':
          $ref: '#/components/responses/Unauthorized'
        '404':
          $ref: '#/components/responses/NotFound'
        '409':
          description: Невозможно удалить (есть зависимости)
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
  
  # Специальные endpoints для бизнес-логики
  /[resources]/{id}/[action]:
    post:
      tags:
        - [Resource]
      summary: [Действие над ресурсом]
      description: |
        [Описание из functions.md]
        Источник: F-XXX-BL1
      operationId: [actionResource]
      parameters:
        - $ref: '#/components/parameters/PathId'
      requestBody:
        required: false
        content:
          application/json:
            schema:
              type: object
              properties:
                [параметры действия]
      responses:
        '200':
          description: Действие выполнено
        '400':
          $ref: '#/components/responses/BadRequest'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '404':
          $ref: '#/components/responses/NotFound'
        '409':
          description: Действие невозможно в текущем состоянии

# Webhooks (если есть)
webhooks:
  [entityCreated]:
    post:
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                event:
                  type: string
                  enum: [entity.created]
                data:
                  $ref: '#/components/schemas/[EntityName]'
      responses:
        '200':
          description: Webhook обработан
```

==================================================
ФАЗА 4: ПРИМЕРЫ ИСПОЛЬЗОВАНИЯ
==================================================
Добавь в спецификацию x-examples:
```yaml
x-examples:
  - name: "Создание с минимальными данными"
    request:
      method: POST
      path: /resources
      body:
        field1: "value1"
    response:
      status: 201
      body:
        id: "uuid"
        field1: "value1"
  
  - name: "Ошибка валидации"
    request:
      method: POST
      path: /resources
      body:
        field1: ""
    response:
      status: 422
      body:
        code: "VALIDATION_ERROR"
        errors:
          - field: "field1"
            message: "Поле обязательно"
```

==================================================
ФАЗА 5: ВАЛИДАЦИЯ И ДОКУМЕНТАЦИЯ
==================================================

ПРОВЕРЬ:
- [ ] Все функции из functions.md покрыты endpoints
- [ ] Все сущности из entities.md имеют схемы
- [ ] HTTP статусы соответствуют REST
- [ ] Есть примеры для всех endpoints
- [ ] Безопасность настроена правильно
- [ ] Пагинация единообразна
- [ ] Версионирование реализовано

ДОКУМЕНТАЦИЯ:
Добавь в каждый endpoint:
- summary - короткое описание
- description - детальное с источниками
- tags - группировка
- x-requirements - ссылка на требования
- x-implementation - ссылка на функцию