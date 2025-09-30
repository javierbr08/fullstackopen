sequenceDiagram
participant browser
participant server

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note
    activate server
    server-->>browser: 302 Found → Redirect to https://studies.cs.helsinki.fi/exampleapp/notes
    deactivate server

    Note right of browser: The browser follows the redirect and requests the updated notes page.

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/notes
    activate server
    server-->>browser: 200 OK → HTML template returned
    deactivate server

    Note right of browser: The browser parses the HTML and begins building the DOM structure.

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
    activate server
    server-->>browser: 200 OK → CSS stylesheet returned
    deactivate server

    Note right of browser: The browser applies the CSS styles to render the visual layout.

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.js
    activate server
    server-->>browser: 200 OK → JavaScript file returned
    deactivate server

    Note right of browser: The browser executes the JavaScript, which includes logic to fetch and display notes.

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
    activate server
    server-->>browser: 200 OK → JSON data returned
    deactivate server

    Note right of browser: The browser processes the JSON and dynamically renders the notes on the page.
