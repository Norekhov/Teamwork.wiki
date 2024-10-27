openapi: 3.0.0
info:
  title: Рекомендательная система банка "Стар"
  description: REST API для получения рекомендаций и управления ими
  version: 1.0.0
servers:
  - url: http://localhost:8080
    description: Локальный сервер
paths:
  /recommendation/{userId}:
    get:
      summary: Получить рекомендации для пользователя
      description: Возвращает список рекомендаций для указанного пользователя
      parameters:
        - name: userId
          in: path
          description: Идентификатор пользователя
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Успешный ответ
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/UserRecommendationsResponse'
        '404':
          description: Рекомендации не найдены
  /recommendation:
    post:
      summary: Добавить новую рекомендацию
      description: Добавляет новую рекомендацию в систему
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Recommendation'
      responses:
        '200':
          description: Успешный ответ
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Recommendation'
        '400':
          description: Неверный запрос
  /recommendation/{recommendationId}:
    delete:
      summary: Удалить рекомендацию
      description: Удаляет рекомендацию по указанному идентификатору
      parameters:
        - name: recommendationId
          in: path
          description: Идентификатор рекомендации
          required: true
          schema:
            type: string
      responses:
        '204':
          description: Успешное удаление
        '404':
          description: Рекомендация не найдена
  /recommendation:
    get:
      summary: Получить все рекомендации
      description: Возвращает список всех рекомендаций в системе
      responses:
        '200':
          description: Успешный ответ
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/GetAllRecommendationsResponse'
  /rule:
    post:
      summary: Добавить новое правило рекомендации
      description: Добавляет новое правило рекомендации в систему
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RecommendationRule'
      responses:
        '200':
          description: Успешный ответ
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RecommendationRule'
        '400':
          description: Неверный запрос
  /rule/{ruleId}:
    delete:
      summary: Удалить правило рекомендации
      description: Удаляет правило рекомендации по указанному идентификатору
      parameters:
        - name: ruleId
          in: path
          description: Идентификатор правила
          required: true
          schema:
            type: integer
      responses:
        '204':
          description: Успешное удаление
        '404':
          description: Правило не найдено
  /rule:
    get:
      summary: Получить все правила рекомендаций
      description: Возвращает список всех правил рекомендаций в системе
      responses:
        '200':
          description: Успешный ответ
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/RecommendationRule'
components:
  schemas:
    Recommendation:
      type: object
      properties:
        id:
          type: integer
        productId:
          type: string
        productName:
          type: string
        productText:
          type: string
        rule:
          type: array
          items:
            $ref: '#/components/schemas/RecommendationRule'
    RecommendationRule:
      type: object
      properties:
        id:
          type: integer
        query:
          type: string
        arguments:
          type: array
          items:
            type: string
        negate:
          type: boolean
        alternativeRuleId:
          type: integer
    UserRecommendationsResponse:
      type: object
      properties:
        userId:
          type: string
        recommendationList:
          type: array
          items:
            $ref: '#/components/schemas/Recommendation'
    GetAllRecommendationsResponse:
      type: object
      properties:
        data:
          type: array
          items:
            $ref: '#/components/schemas/Recommendation'