В mermaid нет activity diagramm :( вот самое близкое что я нашёл:

```mermaid
stateDiagram-v2
    direction TB

    state Client {
        direction TB

        [*] --> doLogin
        doLogin --> login
        storeToken --> [*]
        showError --> [*]
    }

    state API {
        direction TB
        login --> HandleAuth
        respondOk
        respondUnauthorized
    }

    state Cognito {
        direction TB

        state is_logged_in <<choice>>
        HandleAuth --> is_logged_in
        is_logged_in --> returnToken: yes
        is_logged_in --> reject : no
        returnToken
        reject
    }

    respondOk --> storeToken
    respondUnauthorized --> showError

    returnToken --> respondOk
    reject --> respondUnauthorized
```