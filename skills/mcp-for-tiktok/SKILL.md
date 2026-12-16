---
name: mcp-for-tiktok
description: The user's own TikTok account through TikTok's official API: profile and daily insights (tiktok_official_get_profile), posts with metrics (tiktok_official_list_posts), comments (tiktok_official_list_comments, tiktok_official_reply_comment, tiktok_official_hide_comments). Always show reply text and get approval before posting. Publishing (tiktok_official_publish_video, tiktok_official_publish_photos) is beta and requires the commercial-content labels. Remote server at https://api.mcp.ai/p_tiktok_official.
---

# MCP for TikTok — REST API skill

Você tem acesso à **MCP for TikTok** REST API na MCP.AI.

> Conecte a sua conta TikTok ao Claude, ChatGPT, Cursor ou ao seu agente pela API oficial do TikTok. Entre com o login do TikTok (a senha nunca passa pela mcp.ai); o agente lê métricas do perfil e de cada vídeo, lê os comentários, sugere respostas que você aprova e oculta spam. Publicar vídeo e carrossel de fotos e o webhook de comentário novo estão em beta. Hospedado: uma URL, nada para instalar.

## Base URL

```
https://api.mcp.ai/api/tiktok_official
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/tiktok_official/create/comment \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"video_id":"...","text":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/tiktok_official/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (14)

#### `tiktok_official_create_comment`

Escreve um comentário novo da conta num post dela, depois da sua aprovação do texto. _(POST /api/tiktok_official/create/comment)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `video_id` | string | Sim | Post id. |
| `text` | string | Sim |  |
| `account` | string | Não | Which connected TikTok account (@username, id or label) when there is more than one. See tiktok_official_list_accounts. |
| `video_ids` | string[] | Não | Bulk mode: multiple values for video_id |

#### `tiktok_official_delete_comments`

Apaga comentários que a própria conta escreveu. _(POST /api/tiktok_official/delete/comments)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `comment_ids` | string[] | Sim |  |
| `account` | string | Não | Which connected TikTok account (@username, id or label) when there is more than one. See tiktok_official_list_accounts. |

#### `tiktok_official_get_post_settings`

Opções de publicação que a conta permite: privacidade, comentários, dueto, costura e duração máxima do vídeo. _(POST /api/tiktok_official/get/post/settings)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Which connected TikTok account (@username, id or label) when there is more than one. See tiktok_official_list_accounts. |

#### `tiktok_official_get_profile`

Perfil da conta (seguidores, curtidas, vídeos) e métricas por dia: visualizações, visitas ao perfil, curtidas, comentários, compartilhamentos e seguidores ganhos. _(POST /api/tiktok_official/get/profile)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `start_date` | string | Não | Start date YYYY-MM-DD (UTC). Default: today minus 7 days. |
| `end_date` | string | Não | End date YYYY-MM-DD (UTC). Default: yesterday. |
| `include_insights` | boolean | Não | Include daily metrics and audience (default true). |
| `account` | string | Não | Which connected TikTok account (@username, id or label) when there is more than one. See tiktok_official_list_accounts. |

#### `tiktok_official_get_publish_status`

Beta: andamento de uma publicação (processando, publicada com o id do post, ou falhou com o motivo). _(POST /api/tiktok_official/get/publish/status)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `publish_ids` | string[] | Sim |  |
| `account` | string | Não | Which connected TikTok account (@username, id or label) when there is more than one. See tiktok_official_list_accounts. |

#### `tiktok_official_hide_comments_hide`

Oculta comentários de um post (o autor continua vendo). _(POST /api/tiktok_official/hide/comments/hide)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `video_id` | string | Sim | Post id. |
| `comment_ids` | string[] | Sim |  |
| `account` | string | Não | Which connected TikTok account (@username, id or label) when there is more than one. See tiktok_official_list_accounts. |

#### `tiktok_official_hide_comments_unhide`

Volta a mostrar comentários ocultados. _(POST /api/tiktok_official/hide/comments/unhide)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `video_id` | string | Sim | Post id. |
| `comment_ids` | string[] | Sim |  |
| `account` | string | Não | Which connected TikTok account (@username, id or label) when there is more than one. See tiktok_official_list_accounts. |

#### `tiktok_official_list_accounts`

Lista as contas TikTok conectadas (id, @usuário, nome e se é conta Business). _(POST /api/tiktok_official/list/accounts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Which connected TikTok account (@username, id or label) when there is more than one. See tiktok_official_list_accounts. |

#### `tiktok_official_list_comment_replies`

Todas as respostas de um comentário. _(POST /api/tiktok_official/list/comment/replies)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `video_id` | string | Sim | Post id. |
| `comment_id` | string | Sim | Top-level comment id. |
| `status` | string | Não |  (PUBLIC, ALL) |
| `sort_field` | string | Não |  (likes, replies, create_time) |
| `sort_order` | string | Não |  (asc, desc) |
| `cursor` | integer | Não |  |
| `max_count` | integer | Não |  |
| `account` | string | Não | Which connected TikTok account (@username, id or label) when there is more than one. See tiktok_official_list_accounts. |
| `video_ids` | string[] | Não | Bulk mode: multiple values for video_id |
| `comment_ids` | string[] | Não | Bulk mode: multiple values for comment_id |

#### `tiktok_official_list_comments`

Comentários de um post (texto, autor, curtidas, respostas e se está visível), com até 3 respostas por comentário. _(POST /api/tiktok_official/list/comments)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `video_id` | string | Sim | Post id (item_id from tiktok_official_list_posts). |
| `comment_ids` | string[] | Não | Only these comments. |
| `include_replies` | boolean | Não | Include up to 3 replies per comment. |
| `status` | string | Não | PUBLIC = only public; ALL = public and hidden (default ALL). (PUBLIC, ALL) |
| `sort_field` | string | Não |  (likes, replies, create_time) |
| `sort_order` | string | Não |  (asc, desc, smart) |
| `cursor` | integer | Não |  |
| `max_count` | integer | Não | Max 30, default 20. |
| `account` | string | Não | Which connected TikTok account (@username, id or label) when there is more than one. See tiktok_official_list_accounts. |

#### `tiktok_official_list_posts`

Posts da conta, do mais novo ao mais antigo, com legenda, link, visualizações, curtidas, comentários, compartilhamentos, alcance e tempo de exibição. _(POST /api/tiktok_official/list/posts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `video_ids` | string[] | Não | Fetch only these post ids (item_id). |
| `cursor` | integer | Não | Cursor from the previous page. |
| `max_count` | integer | Não | Posts per page (max 20, default 10). |
| `include_insights` | boolean | Não | Include watch-time and audience insights (default true). |
| `account` | string | Não | Which connected TikTok account (@username, id or label) when there is more than one. See tiktok_official_list_accounts. |

#### `tiktok_official_publish_photos`

Beta: publica um carrossel de 1 a 35 fotos (ou salva como rascunho), com privacidade e rótulos, depois da sua aprovação. _(POST /api/tiktok_official/publish/photos)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `images` | object[] | Não | Images in order: each with upload_id OR url. |
| `image_urls` | string[] | Não | Shortcut: image https URLs in order (same as images with url). |
| `file_path` | string | Não | Path of one image on the user's machine, used only to build an upload command. |
| `privacy_level` | string | Não | Required to publish: who can see the post. Ask the user. (PUBLIC_TO_EVERYONE, MUTUAL_FOLLOW_FRIENDS, FOLLOWER_OF_CREATOR, SELF_ONLY) |
| `title` | string | Não |  |
| `caption` | string | Não |  |
| `photo_cover_index` | integer | Não | Which image is the cover (0 = first). |
| `auto_add_music` | boolean | Não | Let TikTok add recommended music (can be changed later in the app). |
| `is_brand_organic` | boolean | Sim | Required. true = the post promotes the account owner's own business/brand ("Promotional content" label). Ask the user; never assume. |
| `is_branded_content` | boolean | Sim | Required. true = paid partnership with a third-party brand ("Paid partnership" label). Ask the user; never assume. |
| `is_ai_generated` | boolean | Não | true = label the post "Creator labeled as AI-generated" (permanent). Set true whenever the media was generated or significantly edited by AI. |
| `disable_comment` | boolean | Não |  |
| `is_draft` | boolean | Não | true = save as a draft in the TikTok app instead of publishing. |
| `account` | string | Não | Which connected TikTok account (@username, id or label) when there is more than one. See tiktok_official_list_accounts. |

#### `tiktok_official_publish_video`

Beta: publica um vídeo na conta (ou manda como rascunho para o app do TikTok), com os rótulos de conteúdo comercial e de IA, depois da sua aprovação. _(POST /api/tiktok_official/publish/video)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `upload_id` | string | Não | upl_… id returned by this tool's upload command. |
| `video_url` | string | Não | Public https URL of the video (copied to our verified host before publishing). |
| `file_path` | string | Não | Path of the file on the user's machine, used only to build the upload command. |
| `caption` | string | Não | Caption with #hashtags and @mentions. |
| `is_brand_organic` | boolean | Sim | Required. true = the post promotes the account owner's own business/brand ("Promotional content" label). Ask the user; never assume. |
| `is_branded_content` | boolean | Sim | Required. true = paid partnership with a third-party brand ("Paid partnership" label). Ask the user; never assume. |
| `is_ai_generated` | boolean | Não | true = label the post "Creator labeled as AI-generated" (permanent). Set true whenever the media was generated or significantly edited by AI. |
| `disable_comment` | boolean | Não | true = turn comments off for this post. |
| `disable_duet` | boolean | Não |  |
| `disable_stitch` | boolean | Não |  |
| `thumbnail_offset` | integer | Não | Cover frame, in ms from the start. |
| `upload_to_draft` | boolean | Não | true = send to the TikTok app inbox as a draft for the user to finish and post (other options are ignored). |
| `account` | string | Não | Which connected TikTok account (@username, id or label) when there is more than one. See tiktok_official_list_accounts. |
| `upload_ids` | string[] | Não | Bulk mode: multiple values for upload_id |

#### `tiktok_official_reply_comment`

Responde comentários em nome da conta (até 1.200 caracteres), depois da sua aprovação do texto. _(POST /api/tiktok_official/reply/comment)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `replies` | object[] | Sim |  |
| `account` | string | Não | Which connected TikTok account (@username, id or label) when there is more than one. See tiktok_official_list_accounts. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_tiktok_official` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
