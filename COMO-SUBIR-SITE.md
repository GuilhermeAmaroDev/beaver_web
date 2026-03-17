# Como registrar e subir o site da Beaver Web Studio

Resumo do que você precisa e das opções (grátis e pagas).

---

## Domínio: precisa comprar?

**Não é obrigatório**, mas é o que deixa a marca profissional.

| Opção | Exemplo | Custo |
|-------|---------|--------|
| **Com domínio próprio** | `beaverwebstudio.com.br` ou `beaverwebstudio.com` | Pago (domínio + hospedagem ou só hospedagem grátis) |
| **Sem domínio (subdomínio grátis)** | `beaverwebstudio.netlify.app` ou `seu-usuario.github.io` | Grátis |

- **Com domínio:** você compra um nome (ex.: Registro.br, GoDaddy, Namecheap) e depois aponta ele para o serviço onde o site está hospedado.
- **Sem domínio:** você sobe o site em um serviço grátis e usa o endereço que eles dão (ex.: `beaverwebstudio.netlify.app`).

---

## Passo a passo (jeito mais simples, grátis)

### 1. Subir o site (hospedagem grátis)

Você só precisa **enviar a pasta do projeto** (com `index.html`, `identidade/`, etc.) para um desses:

- **[Netlify](https://www.netlify.com)** — arrastar a pasta no site ou conectar um repositório Git.
- **[Vercel](https://vercel.com)** — ideal se usar Git; sobe em poucos cliques.
- **[GitHub Pages](https://pages.github.com)** — grátis; você sobe o código no GitHub e ativa “Pages”.

**Exemplo no Netlify (sem código):**

1. Acesse [netlify.com](https://www.netlify.com) e crie uma conta (grátis).
2. Arraste a pasta `agencia-digital` (ou só os arquivos: `index.html` + pasta `identidade`) na área “Drag and drop your site output folder here”.
3. Pronto. Eles geram um link tipo `nome-aleatorio.netlify.app`. Você pode mudar o nome em **Site settings → Domain management** para algo como `beaverwebstudio.netlify.app`.

Assim você **já está “registrado” e com o site no ar** — só que com o endereço deles (ex.: `beaverwebstudio.netlify.app`).

---

### 2. (Opcional) Comprar domínio e usar no mesmo site

Se quiser **beaverwebstudio.com.br** ou **beaverwebstudio.com**:

1. **Comprar o domínio**
   - **.com.br:** [Registro.br](https://registro.br) — barato, processo simples.
   - **.com / outros:** GoDaddy, Namecheap, Google Domains, etc.

2. **Apontar o domínio para o Netlify (ou outro)**
   - No Netlify: **Site settings → Domain management → Add custom domain**.
   - Coloque seu domínio (ex.: `beaverwebstudio.com.br`).
   - O Netlify mostra quais registros DNS você deve configurar no lugar onde comprou o domínio (geralmente “A” ou “CNAME”). Você copia e cola no painel do Registro.br (ou da loja onde comprou).

Depois que o DNS propagar (pode levar alguns minutos ou até 48h), o site abre no seu domínio.

---

## Resumindo

| O que você quer | O que fazer |
|-----------------|------------|
| **Só colocar no ar rápido e grátis** | Subir no Netlify (ou Vercel/GitHub Pages) e usar o link que eles dão (ex.: `beaverwebstudio.netlify.app`). **Não precisa comprar domínio.** |
| **Site no ar + endereço profissional** | Subir no Netlify (ou outro) e depois comprar domínio (ex.: Registro.br) e apontar para o Netlify. |

Você **não é obrigado a comprar domínio** para “registrar” ou subir o site. Comprar domínio é para ter um endereço próprio (beaverwebstudio.com.br, etc.) e parecer mais profissional.

Se quiser, no próximo passo dá para fazer um guia só para Netlify (com prints) ou para conectar um domínio do Registro.br ao Netlify.
