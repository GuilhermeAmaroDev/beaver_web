# Beaver Web Studio — Identidade e site

Identidade visual e página inicial da **Beaver Web Studio**. Storytelling: construção, solidez e presença na web — *construindo sua presença na web*.

## Estrutura

- **`identidade/`**
  - **`GUIA-DE-MARCA.md`** — Guia de identidade (nome, storytelling, cores, tipografia, tom de voz). Use como referência em todos os materiais e sites.
  - **`design-tokens.css`** — Variáveis CSS (cores, fontes, espaçamentos). Importe nos seus sites para manter a identidade.

- **`index.html`** — Página inicial (hero, serviços, portfólio, feedbacks, sobre, contato).

- **`portfolio/`** — Páginas de projetos conceituais e demos de design.

## Como usar nos seus sites

1. **Cores e tipografia:** inclua no seu projeto:
   ```html
   <link rel="stylesheet" href="identidade/design-tokens.css">
   ```
   Depois use as variáveis no CSS (ex.: `color: var(--color-secondary);`, `font-family: var(--font-heading);`).

2. **Identidade:** nome **Beaver Web Studio**. O guia traz storytelling (castor = construção, solidez), cores (marrom castor, âmbar, teal) e tipografia (DM Sans, Nunito).

3. **Rodar o site:**
   ```bash
   npm install
   npm run dev
   ```
   Ou use `npm start`. O servidor sobe na porta 3000 (ou outra se estiver ocupada). Abra no navegador o endereço que aparecer no terminal (ex.: http://localhost:3000).

## Próximos passos

- Trocar e-mail e links de contato no `index.html` se necessário.
- Reutilizar `design-tokens.css` em cada novo site que criar.
