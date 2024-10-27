   ```mermaid 
stateDiagram-v2
    direction TB

    state Client {
        direction TB

        [*] --> getRecommendations
        getRecommendations --> checkRecommendations
        addRecommendation --> checkUniqueness
        deleteRecommendation --> checkExistence
        getAllRecommendations --> checkAllRecommendations
        returnRecommendations --> [*]
        returnEmptyList --> [*]
        returnError --> [*]
    }

    state API {
        direction TB
        checkRecommendations --> HandleRecommendations
        checkUniqueness --> HandleUniqueness
        checkExistence --> HandleExistence
        checkAllRecommendations --> HandleAllRecommendations
        respondOk
        respondNotFound
        respondError
    }

    state Database {
        direction TB

        state hasRecommendations <<choice>>
        state isUnique <<choice>>
        state exists <<choice>>
        state hasAllRecommendations <<choice>>

        HandleRecommendations --> hasRecommendations
        hasRecommendations --> returnRecommendations: yes
        hasRecommendations --> returnEmptyList : no

        HandleUniqueness --> isUnique
        isUnique --> saveRecommendation: yes
        isUnique --> returnError : no

        HandleExistence --> exists
        exists --> deleteRecommendation: yes
        exists --> returnError : no

        HandleAllRecommendations --> hasAllRecommendations
        hasAllRecommendations --> returnAllRecommendations: yes
        hasAllRecommendations --> returnEmptyList : no

        saveRecommendation
        deleteRecommendation
        returnAllRecommendations
    }

    respondOk --> returnRecommendations
    respondOk --> returnAllRecommendations
    respondNotFound --> returnEmptyList
    respondError --> returnError

    saveRecommendation --> respondOk
    deleteRecommendation --> respondOk
    returnAllRecommendations --> respondOk
    returnError --> respondError
```

# Описание

***

### **1. Получение рекомендаций для пользователя:**

1.1 Пользователь отправляет запрос на получение рекомендаций по userId.  

1.2 Система проверяет наличие рекомендаций для данного пользователя.  

1.3 Если рекомендации есть, они возвращаются пользователю.  

1.4 Если рекомендаций нет, возвращается пустой список.  


***

### **2.Добавление новой рекомендации:**

2.1 Администратор отправляет запрос на добавление новой рекомендации.  

2.2 Система проверяет уникальность рекомендации.  

2.3 Если рекомендация уникальна, она сохраняется в базе данных.  

2.4 Если рекомендация не уникальна, возвращается ошибка.  

***


### **3. Удаление рекомендации:**

3.1 Администратор отправляет запрос на удаление рекомендации по recommendation_id.  

3.2 Система проверяет наличие рекомендации.  

3.3 Если рекомендация существует, она удаляется из базы данных.  

3.4 Если рекомендация не существует, возвращается ошибка.  

***


### **4. Получение всех рекомендаций:**

4.1 Пользователь или администратор отправляет запрос на получение всех рекомендаций.  

4.2 Система проверяет наличие рекомендаций.  

4.3 Если рекомендации есть, они возвращаются пользователю.  

4.4 Если рекомендаций нет, возвращается пустой список.  
