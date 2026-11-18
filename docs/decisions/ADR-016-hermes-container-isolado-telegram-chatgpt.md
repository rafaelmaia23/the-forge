# ADR-016 — Hermes Agent em container isolado, Telegram por polling e modelo pela assinatura ChatGPT Plus

**Status:** Aceito
**Data:** 2026-11-17

---

## Contexto

O homelab passa a hospedar um agente pessoal (Hermes Agent, Nous Research):
um processo sempre ligado que conversa pelo Telegram, executa comandos,
navega na web, agenda tarefas (cron) e acumula memória e skills.

Três forças:

1. **O agente executa comandos gerados por um LLM.** Onde esses comandos
   rodam define o estrago de um erro do modelo ou de um prompt injection
   vindo de uma página ou documento que o agente leu.
2. **O acesso precisa funcionar da rua** sem depender da Tailscale ligada no
   celular — e o host tem IP público.
3. **Orçamento:** a assinatura ChatGPT Plus já é paga; API por token e a
   assinatura do Claude ficam fora do uso diário do agente.

## Decisão

- **Execução:** imagem oficial `nousresearch/hermes-agent:stable` como stack
  `services/hermes/`, na rede `proxy`, **sem `ports:` e sem
  `/var/run/docker.sock`**. Backend de terminal `local`, ou seja, dentro do
  container, como usuário sem privilégio. Único dado persistente:
  `/mnt/data/hermes`.
- **Canal:** Telegram em long polling, com `TELEGRAM_ALLOWED_USERS` contendo
  só o ID do dono. Nenhuma porta de entrada.
- **Painel:** só pela Tailscale — NPM com Access List `tailscale-only` **e**
  basic auth do próprio Hermes.
- **Modelo:** provider `openai-codex` com login OAuth (device code) na conta
  ChatGPT Plus. Luna como padrão; Terra sob demanda via `/model`.
- **Nesta etapa, o Hermes não administra o servidor.** Ele não sobe, para nem
  recria containers e não lê logs do host. Como isso vai funcionar depois
  (Hermes abrindo PR + agente admin sob demanda, ou wrappers restritos) fica
  para um ADR próprio. A direção preferida hoje é a primeira.

## Justificativa

**Sem docker.sock:** o socket equivale a root no host. Com ele, um comando
gerado pelo modelo poderia subir um container privilegiado e alcançar todo o
homelab (Nextcloud, `~/.homelab/secrets.env`). Um socket-proxy reduz isso,
mas ainda deixa `inspect` vazar variáveis de ambiente de outros containers
para o contexto do modelo — risco desnecessário para um assistente geral.

**Polling em vez de webhook:** o container só faz requisições de saída para
`api.telegram.org`. O celular fala com o Telegram, não com a VPS. Nada fica
exposto; a superfície é a allowlist e o sigilo do token.

**Agente 24/7 ≠ agente admin:** o Hermes fica sempre ligado, recebe texto de
fora (Telegram, web) e age sozinho com um modelo mais barato. Esse perfil é o
oposto do que se quer para quem mexe no host: sessão supervisionada, curta e
com aprovação explícita.

**ChatGPT Plus via Codex OAuth:** é o caminho suportado pelo Hermes para usar
uma assinatura em vez de API. O equivalente da Anthropic exige créditos extras
do plano Max.

## Consequências

**Positivas:**
- Um erro do agente fica contido no container e em `/mnt/data/hermes`
- Funciona de qualquer rede sem abrir porta nem depender da tailnet
- Custo marginal zero sobre a assinatura já paga

**Atenção:**
- A cota do Plus é compartilhada com o Codex CLI (e, a partir de dez/2026,
  com o próprio ChatGPT). Esgotada a janela, o agente devolve erro até o reset
- O login do Plus não é uma API key: ferramentas que exigem `OPENAI_API_KEY`
  (ex: modelo auxiliar de visão) não funcionam com ele
- A conta do Telegram vira credencial do agente — verificação em duas etapas
  obrigatória
- `/mnt/data/hermes` contém token do bot e login do ChatGPT: backup cifrado
- A integração Codex OAuth já teve regressões; manter a imagem atualizada
