# Publicar o site (GitHub Pages) e verificar no TikTok

Objetivo: ter 3 URLs públicas e **verificáveis** para o app do TikTok:
- Site (Web/Desktop URL)
- Terms of Service
- Privacy Policy

As páginas já estão prontas na pasta `docs/` (`index.html`, `legal/terms.html`, `legal/privacy.html`).

## Parte 1 — Publicar no GitHub Pages

1. Crie uma conta em https://github.com (se não tiver). Use o e-mail `jony.shortup@gmail.com`.
2. Clique em **New repository**. Nome sugerido: `shortsup`. Deixe **Public**. Crie.
3. Na página do repo vazio, clique em **uploading an existing file**.
4. Arraste a pasta `docs` inteira (com `index.html` e a subpasta `legal/`) para o navegador. Commit.
   - Alternativa sem código: você pode subir só a pasta `docs`. O resto do projeto não precisa ir pro GitHub.
5. Vá em **Settings → Pages**.
6. Em **Source**, escolha: Branch `main` + pasta **`/docs`**. Salve.
7. Aguarde ~1 min. O GitHub mostra a URL publicada, no formato:
   ```
   https://SEU_USUARIO.github.io/shortsup/
   ```

Suas 3 URLs ficam:

| Campo no TikTok | URL |
|---|---|
| Web/Desktop URL | `https://SEU_USUARIO.github.io/shortsup/` |
| Terms of Service URL | `https://SEU_USUARIO.github.io/shortsup/legal/terms.html` |
| Privacy Policy URL | `https://SEU_USUARIO.github.io/shortsup/legal/privacy.html` |

(Troque `SEU_USUARIO` pelo seu usuário do GitHub.)

## Parte 2 — Verificar a URL no TikTok

No app do TikTok, no campo Web/Desktop URL, clique em **Verify URL properties** → aparece a janela "URL properties".

1. Escolha **Add property → URL prefix**.
2. Cole o prefixo: `https://SEU_USUARIO.github.io/shortsup/`
3. O TikTok vai te dar um **arquivo de assinatura** para baixar, com nome tipo `tiktokXXXXXXXXXXXX.txt`.
4. Coloque esse arquivo dentro da pasta `docs/` do seu repositório (mesmo nível do `index.html`) e faça upload/commit no GitHub.
   - Ele ficará acessível em `https://SEU_USUARIO.github.io/shortsup/tiktokXXXXXXXXXXXX.txt`.
5. Volte ao TikTok e clique em **Continue to verify / Verify properties**.
6. Deve virar **Verified**. Pronto — cole as URLs de ToS e Privacy também (ficam cobertas pelo mesmo prefixo verificado).

> Dica: como a verificação é por **prefixo**, um único arquivo valida o site e as páginas de ToS/Privacy de uma vez (todas estão sob o mesmo prefixo).

## Importante
- **NÃO** use `app.n8n.cloud` — não é seu, não dá pra verificar.
- As URLs precisam continuar no ar (o revisor do TikTok as abre). GitHub Pages fica no ar de graça, sem prazo.
- Quando o TikTok gerar o `tiktokXXXX.txt`, me manda o nome/conteúdo se quiser que eu confirme onde colocar.
