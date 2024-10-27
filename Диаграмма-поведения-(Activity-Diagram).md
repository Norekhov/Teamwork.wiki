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