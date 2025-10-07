sequenceDiagram
    participant browser
    participant server

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note  {note:'hey'}
    activate server
    server-->>browser: HTML document
    deactivate server
    
    Note Left of browser: The server perfoms POST operation and add the note data "hey" to the data.json and it responds with 302 code which is URL direct where it tells browser to perform new HTTP GET request to reload the notes page which indicates the user that their note was added.

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/notes
    activate server
    server-->>browser: HTML document
    deactivate serve

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
    activate server
    server-->>browser: the css file
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.js
    activate server
    server-->>browser: the JavaScript file
    deactivate server

    Note right of browser: The browser starts executing the JavaScript code that fetches the new updated JSON file from the server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
    activate server
    server-->>browser: [{ "content": "HTML is easy", "date": "2023-1-1" }, ... { "content": "hey", "date": "2025-10-7" }]
    deactivate server

    Note right of browser: The browser executes the callback function that renders the notes 