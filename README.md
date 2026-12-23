# Triagem de vagas remotas com IA (n8n + LLM)

Workflow em n8n que busca vagas remotas todo dia no Remotive, usa um LLM para dar nota a cada vaga contra o meu perfil com uma rubrica explícita, guarda tudo numa tabela e me manda as melhores no Telegram.

> 🇺🇸 An n8n workflow that pulls remote job listings from Remotive every day, scores each one against my profile with an LLM using an explicit rubric, stores every result in an n8n Data table and sends the top matches to Telegram.

![Workflow](prints/workflow.png)

## Por que fiz

Procurar vaga remota é repetitivo: abrir dezenas de anúncios, ler descrição longa e descartar a maioria. Trabalhei anos avaliando respostas de IA com rubricas (Appen, TELUS Digital, Outlier), então apliquei a mesma ideia aqui: um modelo faz a primeira triagem com critérios claros e eu só leio o que passou.

## Como funciona

```
Schedule (todo dia 8h) → API do Remotive → uma vaga por item
→ pré-filtro em JavaScript (local aceito: Brasil, LATAM ou mundo)
→ pula vagas que já estão na tabela → limite de 30 por dia
→ LLM com rubrica e saída estruturada (JSON)
→ Data table do n8n (histórico) + filtro nota ≥ 7 → resumo no Telegram
```

- **Pré-filtro em código:** só manda ao modelo vagas que aceitam candidato no Brasil. O código já calcula palavra-chave e data de publicação, pra virar filtro com uma linha.
- **Sem retrabalho:** antes da IA, o fluxo consulta a tabela e pula toda vaga já avaliada. Se a IA falhar numa vaga, ela não é salva e entra de novo no dia seguinte.
- **Rubrica de 0 a 10:** habilidades (0 a 4), nível (0 a 2), localização (0 a 2) e tipo de vaga (0 a 2). O modelo responde em JSON validado por um Structured Output Parser: nota, nível, se vale aplicar, motivos e red flags.
- **Respeita o plano grátis:** a IA avalia 2 vagas por vez com 1 minuto de pausa, dentro do limite por minuto da Groq.
- **Saída:** tabela com o histórico completo e uma mensagem diária só com as vagas de nota 7 ou mais.

## Resultados

_(preencher depois de uma semana rodando)_

- Vagas lidas por dia: X
- Passaram no pré-filtro: X
- Nota 7 ou mais: X
- Conferi manualmente X notas da IA e concordei com X delas. _(contar aqui o que você ajustou na rubrica depois dessa checagem)_

![Tabela](prints/tabela.png) ![Telegram](prints/telegram.png)

## Stack

n8n 3.7 self-hosted (Docker) · Groq com o modelo gpt-oss-20b, no plano gratuito (troca fácil por Claude, OpenAI ou Gemini) · Basic LLM Chain + Structured Output Parser · JavaScript (Code node) · n8n Data tables · Telegram Bot API · API pública do Remotive

## Como rodar

1. Suba o n8n com Docker e abra `http://localhost:5678`.
2. Crie a Data table `triagem_vagas` com as colunas: vaga_id, data, titulo, empresa, local, salario, nota (Number), nivel, vale_aplicar (Boolean), motivos, red_flags, link. As sem tipo indicado são String.
3. Crie um workflow, abra `workflow/triagem-vagas.json` num editor de texto, copie tudo e cole no canvas.
4. Crie as credenciais da Groq e do Telegram dentro dos nós e troque `SEU_CHAT_ID` pelo seu chat.
5. Edite o perfil dentro do prompt do nó "IA avalia a vaga", rode com **Execute workflow** e depois clique em **Publish**.

## Próximos passos

- Gerar um rascunho de carta de apresentação para as vagas com nota 9 ou mais.
- Medir ao longo do tempo a concordância entre a nota da IA e a minha.
- Somar outras fontes com API pública (Himalayas, Jobicy, Remote OK).

## Créditos

Vagas fornecidas pela [Remotive](https://remotive.com). Cada vaga aponta para o anúncio original no Remotive, e a mensagem diária cita a fonte.
