# Сервис рекомендаций для банка "СТАР"

SpringBoot-приложение, которое по endpoint'у:

`GET /recommendation/<user_id>`

должно возвращать рекомендуемые продукты:

`"recommendations": [{"name": <имя продукта>, "id": <id продукта>, "text": "текстовое описание продукта"},...]`

в предоставленной базе данных уже есть:
- пользователи,
- продукты,
- транзакции.

Необходимо только сделать сам сервис рекомендаций, который по id пользователя, проверяет все его транзакции на соответствие списку правил, и возвращает список соответствующих продуктов.

1. [Диаграмма_требований](https://github.com/Norekhov/Teamwork/wiki/Диаграмма-требований)

2. [Трейсинг_требований](https://github.com/Norekhov/Teamwork/wiki/Трейсинг-требований).

3. [Диаграмма_классов](https://github.com/Norekhov/Teamwork/wiki/Диаграмма-классов).

4. [Диаграмма_поведения](https://github.com/Norekhov/Teamwork/wiki/Диаграмма-поведения-(Activity-Diagram)) (Activity Diagram).

5. [REST_API_в_формате_Swagger](https://github.com/Norekhov/Teamwork/wiki/REST-API-в-формате-Swagger).

6. [Диаграмма_размещения](https://github.com/Norekhov/Teamwork/wiki/Диаграмма-размещения).
