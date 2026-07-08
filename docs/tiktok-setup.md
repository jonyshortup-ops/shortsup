# WF7 — Upload TikTok (setup)

Módulo independente que publica no TikTok os shorts já publicados no YouTube, usando a **Content Posting API (Direct Post)** oficial do TikTok.

## ⚠️ Leia antes de tudo: a realidade da auditoria

Ter conta no TikTok **não basta**. A publicação por API exige um **app de desenvolvedor** com o escopo `video.publish`. E o ponto que trava todo mundo:

> **Enquanto o seu app não passar pela auditoria do TikTok, TODO post sai como `SELF_ONLY` (privado, só você vê).** A própria API rejeita qualquer outro nível de privacidade (`unaudited_client_can_only_post_to_private_accounts`). Também há limite de 5 contas autorizando por 24h.

Ou seja: dá pra montar tudo e testar **agora** (o vídeo sobe pro seu perfil como privado), e você libera o público depois que a auditoria for aprovada (pode levar dias/semanas). É o caminho da API oficial que você escolheu.

## Passo 1 — Criar o app no TikTok for Developers

1. Acesse https://developers.tiktok.com e entre com a sua conta do TikTok.
2. Vire developer (aceite os termos) e crie um app em **Manage apps → Connect an app**.
3. Preencha nome, descrição, ícone e site. Guarde o **Client key** e o **Client secret**.
4. Em **Products**, adicione:
   - **Login Kit** (para o OAuth / autorizar sua conta)
   - **Content Posting API** — e dentro dela habilite **Direct Post**.
5. Em **Scopes**, marque: `user.info.basic`, `video.publish`, `video.upload`.
6. Em **Login Kit → Redirect URI**, cadastre **exatamente**: `http://localhost:5680/callback`
   (é o que o helper usa; se o TikTok não aceitar `http://localhost`, cadastre uma URL https que você controle e ajuste o `redirect_uri` em `config/tiktok.json` — o helper obedece o que estiver no arquivo).
7. (Opcional agora, obrigatório para público) Em **Add a Sandbox** você consegue testar antes; e quando quiser tirar do modo privado, submeta o app para **auditoria** em Content Posting API.

## Passo 2 — Preencher as credenciais no projeto

1. Copie o template:
   ```
   copy config\tiktok.json.example config\tiktok.json
   ```
2. Edite `config/tiktok.json` com o **client_key** e **client_secret** do app.
   (o `redirect_uri` já vem como `http://localhost:5680/callback`).

Esses arquivos com segredo já estão no `.gitignore` — não vão pro Git.

## Passo 3 — Autorizar sua conta (gera o token)

Com o app configurado, rode **uma vez** no terminal, dentro da pasta do projeto:

```
node setup\tiktok-auth.js
```

O navegador abre pedindo pra você autorizar o app na sua conta TikTok. Ao aceitar, o helper captura o retorno, troca pelo token e grava `config/tiktok_token.json` (access_token + refresh_token).

- O **access_token** vale ~24h — o WF7 renova sozinho a cada ciclo usando o refresh_token.
- O **refresh_token** vale ~365 dias. Se um dia expirar, é só rodar o helper de novo.

## Passo 4 — Ajustar o WF6 (dependência crítica)

O WF6 (Upload YouTube) apaga o `output/{id}.mp4` logo após subir no YouTube (`limpeza_local`). O TikTok precisa **do mesmo arquivo**, e o WF7 roda logo depois (:50). Então, no n8n, edite o node de limpeza do WF6 para **só apagar o mp4 quando `uploads.tiktok` também já estiver preenchido** (ou desative a limpeza e faça uma limpeza separada no fim do dia). Sem esse ajuste, o WF7 não acha o arquivo e pula o vídeo.

## Passo 5 — Importar e ativar o WF7

1. No n8n (`http://localhost:5678`): **Workflows → Import from File** → `workflows/07-upload-tiktok.json`.
2. Rode **uma vez manualmente** (Execute Workflow) para validar o fluxo com um short que ainda tenha o `.mp4` em `output/`.
3. Confirme no seu perfil do TikTok que o vídeo apareceu (como **privado**, enquanto não auditado).
4. Ative o workflow (toggle **Active**) — ele passa a rodar às **09:50 / 15:50 / 21:50**.

## Configuração (config/publish.json → bloco `tiktok`)

| Campo | O que faz |
|---|---|
| `enabled` | Liga/desliga o WF7 sem mexer no workflow. |
| `privacy_level` | `SELF_ONLY` obrigatório enquanto não auditado. Troque para `PUBLIC_TO_EVERYONE` **após a auditoria**. |
| `disable_comment/duet/stitch` | Permissões de interação do post. |
| `brand_content_toggle` / `brand_organic_toggle` | Parceria paga / divulgação do próprio negócio. Mantenha `false`. |
| `is_aigc` | `true` se o conteúdo for gerado por IA (a spec exige rotular). Cortes de podcast real = `false`. |
| `max_uploads_por_ciclo` | Quantos shorts o WF7 sobe por ciclo. |
| `cover_timestamp_ms` | Frame (ms) usado como capa. |

## Fluxo do WF7 (resumo)

```
Cron :50
  → Selecionar publicado   (shorts com YouTube feito, TikTok pendente e .mp4 local presente)
  → Renovar token          (refresh_token → access_token; regrava tiktok_token.json)
  → Creator info           (valida privacy_level_options)
  → Montar init            (monta post_info + source_info, chunk único)
  → Init upload            (recebe publish_id + upload_url)
  → Ler mp4                (fs → binário base64)
  → Enviar vídeo (PUT)     (upload pro servidor do TikTok)
  → Status fetch           (consulta status da publicação)
  → Registrar TikTok       (grava uploads.tiktok no processed.json)
```

## Limites e custos

- **6 requisições/minuto** por access_token no init; cota diária de posts por usuário. Nossa config (2/ciclo, 3 ciclos) fica folgada.
- A Content Posting API é **gratuita** (sem custo por post). O custo do pipeline continua sendo só a API de IA da seleção/metadados.

## Troubleshooting

| Sintoma | Causa provável / correção |
|---|---|
| `unaudited_client_can_only_post_to_private_accounts` | App não auditado + `privacy_level` ≠ `SELF_ONLY`. Deixe `SELF_ONLY` até auditar. |
| `scope_not_authorized` | Faltou marcar `video.publish` nos scopes ou reautorizar. Rode o helper de novo. |
| `access_token_invalid` | Token expirado e refresh falhou. Rode `node setup/tiktok-auth.js` de novo. |
| WF7 não pega nenhum vídeo | O `.mp4` foi apagado pela limpeza do WF6 antes do TikTok. Ver Passo 4. |
| Redirect recusado no TikTok | `redirect_uri` do app ≠ do `config/tiktok.json`. Têm que ser idênticos. |
