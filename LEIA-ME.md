# Site de casamento – Karis & Kerry

Versão independente do site, pronta para o **GitHub Pages**: sem barra do Claude, sem endereço claude.ai, com todas as fotos incluídas.

```
index.html          → o site
img/capa.jpg        → foto do Topo
img/historia.jpg    → foto de Nossa história
img/flores-*.webp   → flores dos cantos
img/galeria/        → 100 fotos da galeria
img/presentes/      → 115 fotos dos presentes
.nojekyll           → avisa o GitHub para publicar os arquivos como estão
```

## 1. Publicar no GitHub Pages

1. Crie uma conta em github.com (se ainda não tiver).
2. Crie um repositório **público** (ex.: `casamento`), sem README.
3. Envie **todo o conteúdo desta pasta** para o repositório.
   - Pelo site do GitHub, o envio aceita no máximo 100 arquivos por vez. Envie em partes ou use o **GitHub Desktop**.
   - Ou conecte o GitHub ao Claude, e o Claude envia tudo para você.
4. No repositório, vá em **Settings → Pages**:
   - Source: **Deploy from a branch**
   - Branch: **main** / pasta **/ (root)** → Save
5. Em 1 ou 2 minutos, o site fica no ar em `https://SEU-USUARIO.github.io/casamento/`.

## 2. Domínio próprio (ex.: karisekerry.com.br)

1. Registre o domínio em **registro.br** (cerca de R$ 40 por ano).
2. No registro.br, em **DNS → Editar zona**, crie estas entradas:

   | Tipo  | Nome | Valor                   |
   |-------|------|-------------------------|
   | A     | (vazio) | 185.199.108.153      |
   | A     | (vazio) | 185.199.109.153      |
   | A     | (vazio) | 185.199.110.153      |
   | A     | (vazio) | 185.199.111.153      |
   | CNAME | www  | SEU-USUARIO.github.io   |

3. No GitHub, em **Settings → Pages → Custom domain**, digite o domínio (ex.: `karisekerry.com.br`) → Save.
4. Quando aparecer a opção, marque **Enforce HTTPS** (pode levar até 24 h para liberar).

Pronto: o site abre em `https://karisekerry.com.br`.
