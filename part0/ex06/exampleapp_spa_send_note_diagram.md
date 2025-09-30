sequenceDiagram
participant browser
participant server

    browser->>server: https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    activate server
    server-->>browser: 201 Created → {"message":"note created"}
    deactivate server

    Note right of browser: The new note is appended to the existing array. Once the server responds with success, the updated list is re-rendered dynamically in the browser.
