```mermaid
sequenceDiagram
    participant browser
    participant server

    %% AÇÃO DO USUÁRIO
    Note right of browser: O usuário digita uma nova nota no campo de texto e clica em "Salvar"

    %% ENVIO DO FORMULÁRIO (NAVEGADOR → SERVIDOR)
    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note<br>(conteúdo do formulário)
    Note right of browser: O navegador envia a nova nota usando uma requisição POST
    activate server

    %% PROCESSAMENTO NO SERVIDOR
    Note left of server: O servidor salva a nova nota e prepara um redirecionamento
    server-->>browser: HTTP 302 Redirect to /notes
    Note left of server: O servidor envia o redirecionamento para /notes
    deactivate server

    %% REDIRECIONAMENTO AUTOMÁTICO
    Note right of browser: O navegador segue automaticamente o redirecionamento
    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/notes
    activate server
    server-->>browser: HTML document
    deactivate server

    %% REQUISIÇÕES DE RECURSOS DA PÁGINA
    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
    activate server
    server-->>browser: CSS file
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.js
    activate server
    server-->>browser: JavaScript file
    deactivate server

    %% JAVASCRIPT RODANDO NO NAVEGADOR
    Note right of browser: O navegador executa o JavaScript que busca o JSON com as notas atualizadas

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
    activate server
    server-->>browser: JSON com todas as notas (incluindo a nova)
    deactivate server

    %% RENDERIZAÇÃO FINAL
    Note right of browser: O navegador executa a callback e renderiza a lista de notas atualizada na tela
