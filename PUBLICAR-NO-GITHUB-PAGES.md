# Como Publicar o Convite Interativo do Mateo no GitHub Pages (Gratuito)

Esta pasta (`4-convite-web-interativo`) já está 100% pronta para hospedagem gratuita no **GitHub Pages**, com trilha em loop contínuo, efeito parallax no mouse/toque, bichinhos interativos e visualização perfeita no celular e no computador.

> **Importante:** envie **apenas** os arquivos de dentro da pasta `4-convite-web-interativo`:
> - `index.html`
> - `.nojekyll`
> - pasta `assets/` inteira

---

## Opção 1 — Jeito mais fácil (Pelo site do GitHub, sem digitar comandos)

1. Entre em **github.com** e faça login na sua conta (ou crie uma conta gratuita).
2. Clique no botão **+** no canto superior direito → **New repository**.
3. Preencha:
   - **Repository name:** `cha-do-mateo` (pode escolher outro nome curto, sem espaços ou acentos)
   - Deixe marcado como **Public**
   - Clique em **Create repository**.
4. Na tela seguinte, clique no link azul **"uploading an existing file"**.
5. Abra a pasta `4-convite-web-interativo` no Windows Explorer e **arraste tudo para dentro da página do GitHub**:
   - `index.html`
   - `.nojekyll`
   - pasta `assets` inteira
   *(Aguarde o upload terminar e clique no botão verde **Commit changes**).*
6. No repositório, clique na aba **Settings** (Configurações) → no menu lateral esquerdo clique em **Pages**.
7. Em **Build and deployment**:
   - **Source:** deixe `Deploy from a branch`
   - **Branch:** selecione **`main`** e a pasta **`/ (root)`** → clique em **Save**.
8. Aguarde cerca de **1 a 2 minutos** e recarregue a página **Settings → Pages**. Vai aparecer no topo o seu link oficial:
   `https://SEU-USUARIO.github.io/cha-do-mateo/`

---

## Opção 2 — Pelo terminal (Git CLI)

Se preferir publicar pelo PowerShell dentro desta pasta (`4-convite-web-interativo`):

```powershell
cd "C:\Users\matai\.gemini\antigravity\scratch\convite-cha-de-bebe-mateo\kit-1-safari-boho\4-convite-web-interativo"
git init
git config user.name "Seu Nome"
git config user.email "seu-email@exemplo.com"
git add .
git commit -m "Convite web interativo Cha de Bebe do Mateo"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/cha-do-mateo.git
git push -u origin main
```

Depois ative em **Settings → Pages → Branch: `main` / `(root)` → Save**.

---

## Dica bônus: miniatura perfeita no WhatsApp

O arquivo `index.html` já inclui a imagem de prévia (`assets/og-preview.jpg`). Assim que o seu link `https://SEU-USUARIO.github.io/cha-do-mateo/` estiver no ar, se quiser que o WhatsApp mostre a foto grande do convite ao colar o link, me passe seu nome de usuário do GitHub (ou o link publicado) que eu atualizo a URL completa no `og:image`.
