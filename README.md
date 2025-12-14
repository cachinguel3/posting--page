# Posting Page — Desafio Fetch

Esta pequena página permite criar um post (título e conteúdo) e envia um POST para a API pública `https://jsonplaceholder.typicode.com/posts`.

Funcionalidades:
- Form com `input` para título e `textarea` para conteúdo
- Envia via `fetch` um objeto `data` com as propriedades obrigatórias: `title`, `body`, `userId: 1`
- Renderiza o retorno do POST (título, conteúdo e id retornado)

Como testar localmente (Windows / PowerShell):

1. Abra o PowerShell na pasta do projeto (onde está `index.html`).
2. Inicie um servidor HTTP simples (recomendado para evitar problemas de CORS/arquivos locais):

```powershell
python -m http.server 8000
```

3. Abra um navegador e acesse `http://localhost:8000`.
4. Preencha o título e o conteúdo e clique em **Enviar Post**.
5. A área "Resultado do POST" será atualizada com o que a API retornou (o `id` será incluído).

Notas:
- A API é apenas um simulador (jsonplaceholder) e sempre retornará um objeto com `id` (por exemplo `101`).
- Se ocorrer erro de rede, uma mensagem será mostrada no status.

Arquivo principal:
- `index.html` — contém HTML, CSS mínimo e o script JavaScript.

Licença: este projeto é um exercício didático.
