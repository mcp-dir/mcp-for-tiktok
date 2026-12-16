# MCP for TikTok

### A sua conta TikTok, pela API oficial, dentro do Claude, ChatGPT e agentes de IA

> ⚠️ Conector independente da MCP.AI, sem afiliação, patrocínio nem endosso do TikTok. TikTok é marca do grupo ByteDance, citada só para identificar a plataforma.

Conecte a sua conta TikTok ao Claude, ChatGPT, Cursor ou ao seu agente pela API oficial do TikTok. Entre com o login do TikTok (a senha nunca passa pela mcp.ai); o agente lê métricas do perfil e de cada vídeo, lê os comentários, sugere respostas que você aprova e oculta spam. Publicar vídeo e carrossel de fotos e o webhook de comentário novo estão em beta. Hospedado: uma URL, nada para instalar.

- 📊 **Métricas do perfil**: seguidores, curtidas, visualizações por dia, visitas ao perfil e seguidores ganhos, até 60 dias
- 🎬 **Métricas por vídeo**: alcance, tempo de exibição, curtidas, comentários e compartilhamentos
- 💬 **Comentários**: ler, responder depois da sua aprovação, ocultar ou mostrar, apagar os da própria conta
- 👥 **Público** (conta Business): país, gênero e idade de quem assiste
- 🧪 **Beta**: publicar vídeo ou carrossel de 1 a 35 fotos com os rótulos que o TikTok exige; webhook de comentário novo e status da publicação
- 🔑 **Login do TikTok**: sem app de desenvolvedor próprio, o acesso se renova sozinho
- 🌐 **API REST espelhada** para o seu backend, além do MCP

## TikTok Ads

As contas de anúncio ficam num MCP separado, o **TikTok Ads MCP** ([mcp.ai/tiktok_ads](https://mcp.ai/tiktok_ads)): gasto, CTR, CPC, conversões e custo por conversão por campanha, conjunto ou anúncio, e pausar ou mudar orçamento com a sua confirmação. Não cria campanha nem criativo. Lista de espera aberta.

[English version](README.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → cole **Nome** `MCP for TikTok` e **URL** `https://api.mcp.ai/p_tiktok_official`.

### Cursor

[➕ Instalar MCP for TikTok no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=tiktok_official&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF90aWt0b2tfb2ZmaWNpYWwifQ==)

### VS Code (Copilot Chat)

[➕ Instalar MCP for TikTok no VS Code](vscode:mcp/install?name=tiktok_official&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_tiktok_official%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_tiktok_official
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
Como foram as visualizações, curtidas e seguidores do meu TikTok nos últimos 7 dias, comparado com a semana anterior?
Quais dos meus últimos 20 vídeos no TikTok tiveram mais alcance e tempo de exibição? O que eles têm em comum?
Liste os comentários do meu último vídeo que ainda não respondi e sugira uma resposta para cada. Só publique depois que eu aprovar
Encontre comentários de spam nos meus 5 vídeos mais recentes e me mostre antes de ocultar
```

---

## 0 ferramentas disponíveis

| Tool | Descrição |
|---|---|


Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)

---

## Preços

Grátis.

---

## Privacidade & LGPD

- **Sub-processadores**: o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**É um produto do TikTok?**
Não. É um conector independente da MCP.AI que usa a API oficial do TikTok com o login do próprio TikTok. Sem afiliação, patrocínio nem endosso do TikTok.

**Preciso de conta Business?**
Não. Conta pessoal e Business funcionam. Dados de público (país, gênero, idade) só vêm em conta Business.

**Lê DM ou mexe em anúncios?**
Não. Sem mensagens diretas, sem TikTok Ads, sem baixar vídeos e sem perfis de outras pessoas: só a sua própria conta.

**Quanto custa?**
É grátis na MCP.AI.

**O servidor é open source?**
O servidor é proprietário (hospedado). Este repositório é o wrapper público com manifestos, docs e skills, tudo MIT.


---

## Suporte

- 📧 [tiktok_official@mcp.ai](mailto:tiktok_official@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/mcp-for-tiktok/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_tiktok_official` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.
