# Site institucional — Reset de Senha (CBMMG / PRODEMGE)

Site estático para a Chrome Web Store:

| Página | Arquivo | Uso na Store |
|--------|---------|--------------|
| Home | `index.html` | Official URL / Homepage |
| Privacidade | `privacidade.html` | Privacy Policy URL |

Também disponível em `/privacy` e `/privacidade` (redirects no Netlify).

## Estrutura

```
home_privacidade/
├── index.html
├── privacidade.html
├── css/styles.css
├── assets/logo.png
├── netlify.toml
├── CHROME_WEB_STORE.md   ← textos para colar no painel
└── README.md
```

## 1) Criar repositório no GitHub (só esta pasta)

No PowerShell, a partir desta pasta:

```powershell
cd "d:\2.APPS\59.ProjetoResetSenha3\home_privacidade"
git init
git add .
git commit -m "Site institucional Reset Senha CBMMG para Chrome Web Store"
```

No GitHub: **New repository** (ex.: `cbmmg-reset-senha-site`), público ou privado.

```powershell
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/cbmmg-reset-senha-site.git
git push -u origin main
```

> Se preferir manter no monorepo atual, na Netlify defina **Publish directory** = `home_privacidade`.

## 2) Importar na Netlify

1. [app.netlify.com](https://app.netlify.com) → **Add new site** → **Import an existing project**
2. Conecte o GitHub e selecione o repositório
3. Configuração:
   - **Build command:** deixe vazio (ou use o do `netlify.toml`)
   - **Publish directory:** `.` (se o repo for só esta pasta) **ou** `home_privacidade` (se for o monorepo)
4. Deploy
5. (Opcional) Domain settings → nome customizado, ex.: `reset-senha-cbmmg.netlify.app`

## 3) URLs para a Chrome Web Store

Após o deploy, use:

- **Homepage:** `https://SEU-SITE.netlify.app/`
- **Privacy policy:** `https://SEU-SITE.netlify.app/privacidade.html`

Textos prontos para o painel: veja `CHROME_WEB_STORE.md`.

## Pré-visualização local

Abra `index.html` no navegador, ou:

```powershell
npx --yes serve .
```
