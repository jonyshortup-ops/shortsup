# TikTok — o que preencher no formulário do app

## Platforms
Marque **Web**. (A automação roda no backend/n8n e o login é por redirect no navegador.)

## Terms of Service URL / Privacy Policy URL
Precisam ser **URLs públicas acessíveis**. As páginas já estão prontas em `docs/legal/terms.html` e `docs/legal/privacy.html`. Hospede de graça (ver seção "Como hospedar" abaixo) e cole as duas URLs geradas.

## App review — "Explain how each product and scope works"
Cole este texto (em inglês, que é o idioma dos revisores):

---
**Overview.** ShortsUp is a private, single-operator automation that repurposes highlights from publicly available podcast episodes into vertical short-form clips and publishes them to the operator's own TikTok account. There are no external end users; the app serves one authorized account owner.

**Login Kit — scope `user.info.basic`.** After the operator authorizes the app via OAuth, we call `/v2/user/info/` to display the connected account's basic info (username / display name) so the operator can confirm which account will receive the post before publishing. No other profile data is read or stored.

**Content Posting API (Direct Post) — scopes `video.publish` and `video.upload`.** For each clip, the app: (1) calls `/v2/post/publish/creator_info/query/` to fetch the creator's allowed privacy options and render them; (2) calls `/v2/post/publish/video/init/` with the caption, the operator-selected privacy level, and interaction settings; (3) uploads the MP4 file to the returned `upload_url` via `FILE_UPLOAD`; (4) polls `/v2/post/publish/status/fetch/` to confirm the post status. The video is a 1080x1920 clip with burned-in subtitles. The operator always chooses the caption and privacy level, and can revoke access at any time.

**Data handling.** OAuth tokens are stored only on the operator's local machine, used solely for publishing, never shared with third parties. See our Privacy Policy for details.
---

Se o formulário pedir **demonstração em vídeo** (screencast), grave a tela mostrando: autorizar o app → o pipeline gerando um corte → o vídeo aparecendo no perfil do TikTok.

## Como hospedar as duas páginas (grátis, escolha uma)

**Opção A — GitHub Pages (recomendada, já que o projeto é um repo)**
1. Suba o projeto (ou só a pasta `docs/`) para um repositório no GitHub.
2. No repo: Settings → Pages → Source = branch `main`, pasta `/docs`.
3. As URLs ficam:
   - `https://SEU_USUARIO.github.io/SEU_REPO/legal/terms.html`
   - `https://SEU_USUARIO.github.io/SEU_REPO/legal/privacy.html`

**Opção B — Notion (mais rápido, sem código)**
1. Crie duas páginas no Notion, cole o texto de cada documento.
2. Em cada uma: Share → **Publish to web** → copie o link público.

**Opção C — qualquer hospedagem estática** (Netlify Drop, Cloudflare Pages, Vercel): arraste os dois `.html` e use as URLs geradas.

> Importante: as URLs precisam continuar no ar — o revisor do TikTok as abre durante a auditoria, e elas ficam salvas na config do app.

## Você precisa submeter para auditoria agora?
Não necessariamente. Para **testar** (posts SELF_ONLY/privados na sua própria conta), o **Sandbox** basta e você não precisa passar pela auditoria. Só submeta a auditoria quando quiser publicar **público**. Mas ToS, Privacy e Platform são obrigatórios para salvar o app mesmo no sandbox.
