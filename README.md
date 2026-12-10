# 🤖 DexLab Chatbot — Assistente de Pokémon com IA

Chatbot integrado à **DexLab**, uma Pokédex web desenvolvida em grupo na disciplina de Tecnologia para Frontend Avançado (UNIESP, 2026.2). Este repositório documenta **a feature do chatbot**: um widget de chat em React que conversa com um backend Spring Boot, que por sua vez consulta um LLM (Groq) para responder dúvidas sobre Pokémon.

> O projeto completo (catálogo, filtros, design system etc.) está na branch `main`. Esta branch contém apenas a feature do chatbot.

<!-- Adicione aqui um GIF ou print do chat funcionando -->
<!-- ![Demo do chatbot](docs/demo.gif) -->

---

## Visão geral

```
┌──────────────────────┐   POST /chat    ┌──────────────────────┐   /chat/completions   ┌─────────┐
│  React + MUI (Vite)  │ ──────────────► │  Spring Boot 4 (Java │ ────────────────────► │  Groq   │
│  <ChatWidget />      │ ◄────────────── │  21)  /chat          │ ◄──────────────────── │  (LLM)  │
└──────────────────────┘  { reply }      └──────────────────────┘      resposta          └─────────┘
```

- O **front-end** é um widget flutuante (botão + painel) plugado no `App.tsx` com uma única linha: `<ChatWidget />`.
- O **backend** valida a requisição, monta o prompt (system prompt + histórico limitado + mensagem) e chama a API da Groq.
- A **chave da API fica somente no backend**, em variável de ambiente — nunca é exposta ao navegador.

## Funcionalidades

**Front-end**
- Widget flutuante com botão (FAB) e painel de conversa; fecha com `Esc` ou pelo botão.
- Indicador de "digitando", rolagem automática e foco automático no campo de texto.
- `Enter` envia, `Shift+Enter` quebra linha; contador de caracteres (limite de 500).
- Tratamento de erros com mensagens amigáveis e botão **"Tentar novamente"** que reenvia a mesma requisição.
- Timeout de 30 s com mensagem específica; proteção contra envios duplicados enquanto há requisição em andamento.
- Acessibilidade: `role="dialog"`, `role="log"` com `aria-live`, `aria-label` nos controles.
- **Modo mock** para desenvolver a interface sem backend (simula latência e erro — basta digitar "erro" ou "demora").
- Totalmente isolado em `src/chatbot/`, o que evitou conflitos de merge com o restante da equipe.

**Backend**
- Endpoint `POST /chat` com validação (`@Valid`): mensagem obrigatória de até 500 caracteres e histórico de até 10 mensagens.
- Aceita somente os papéis `user` e `assistant` no histórico, impedindo injeção de mensagens `system` pelo cliente.
- Histórico truncado a 4.000 caracteres antes de ir ao LLM, para respeitar os limites de tokens do plano gratuito.
- **System prompt** que restringe o assistente a Pokémon, define tom e formato de resposta curto (adequado a chat mobile) e proíbe pedir ou revelar dados sensíveis.
- Tratamento centralizado de erros (`@RestControllerAdvice`): 400 para entrada inválida, 429 para limite do provedor, 502/503 para falhas de autenticação, conexão ou resposta vazia — sempre com `{ "error": "..." }` em português.
- CORS restrito às origens configuradas, apenas para `/chat`.

## Stack

| Camada | Tecnologias |
| --- | --- |
| Front-end | React 19, TypeScript, Vite 7, MUI 7, CSS |
| Backend | Java 21, Spring Boot 4.1.3 (Web MVC + Validation), `RestClient`, Lombok |
| IA | [Groq API](https://console.groq.com) (compatível com OpenAI) — modelo padrão `openai/gpt-oss-20b` |
| Testes | JUnit 5, Spring MockMvc, Mockito (`@MockitoBean`) |

## Estrutura da feature

```
.
├── src/chatbot/                  # Front-end do chatbot (isolado)
│   ├── ChatWidget.tsx            # UI: botão flutuante, painel, lista de mensagens
│   ├── useChat.ts                # Hook: estado, envio, retry, limite de histórico
│   ├── chatApi.ts                # Cliente HTTP (fetch, timeout, tratamento de erros)
│   ├── mockChatApi.ts            # Respostas simuladas para desenvolvimento
│   ├── config.ts                 # Limites e variáveis de ambiente do Vite
│   ├── types.ts                  # Contratos (ChatMessage, ChatRequest, ChatResponse…)
│   └── chatbot.css
└── server/pokedex/               # Backend Spring Boot
    └── src/main/java/com/chatbox/pokedex/
        ├── controller/           # ChatController + ChatExceptionHandler
        ├── service/              # ChatService + GroqService (prompt e chamada ao LLM)
        ├── dto/                  # Records de requisição/resposta (inclui payload da Groq)
        ├── config/               # CorsConfig
        └── exception/            # GroqException
```

## Contrato da API

**`POST /chat`**

```jsonc
// Requisição
{
  "message": "Qual a fraqueza do Charizard?",
  "history": [
    { "role": "user", "content": "Oi!" },
    { "role": "assistant", "content": "Olá! Como posso ajudar?" }
  ]
}

// Resposta 200
{ "reply": "O Charizard é fraco contra Pedra, Água e Elétrico..." }

// Erro (400 / 429 / 502 / 503)
{ "error": "A mensagem não pode estar vazia." }
```

| Status | Quando acontece |
| --- | --- |
| `400` | Mensagem vazia ou > 500 caracteres, histórico > 10 itens, JSON inválido ou `role` diferente de `user`/`assistant` |
| `429` | Limite de requisições da Groq atingido |
| `502` | Falha de autenticação no provedor, erro do provedor ou resposta vazia |
| `503` | Backend não conseguiu se conectar à Groq |

## Como executar

### Pré-requisitos
- Node.js 20+ e npm
- JDK 21
- Uma chave de API gratuita da [Groq](https://console.groq.com)

### 1. Backend

```bash
cd server/pokedex
cp .env.example .env        # preencha GROQ_API_KEY
```

O Spring Boot lê variáveis de ambiente (ele não carrega o `.env` sozinho). Exporte-as no terminal ou configure-as na sua IDE:

```bash
export GROQ_API_KEY=sua_chave_aqui
# opcionais
export GROQ_MODEL=openai/gpt-oss-20b
export CORS_ALLOWED_ORIGINS=http://localhost:5173

./mvnw spring-boot:run      # sobe em http://localhost:8080
```

Testando rapidamente:

```bash
curl -X POST http://localhost:8080/chat \
  -H "Content-Type: application/json" \
  -d '{"message":"Quem é o Pokémon mais rápido?","history":[]}'
```

### 2. Front-end

```bash
# na raiz do projeto
npm install
cp .env.example .env
```

| Variável | Descrição | Padrão |
| --- | --- | --- |
| `VITE_CHAT_USE_MOCK` | `true` usa respostas simuladas, sem backend | `true` |
| `VITE_CHAT_API_URL` | URL base do backend (ex.: `http://localhost:8080`) | — |

Para usar o backend real, defina `VITE_CHAT_USE_MOCK=false` e `VITE_CHAT_API_URL=http://localhost:8080`, então:

```bash
npm run dev                 # http://localhost:5173
```

### Testes do backend

```bash
cd server/pokedex
./mvnw test
```

Cobrem: resposta bem-sucedida (com e sem histórico), validação de mensagem e histórico, rejeição de papéis inválidos e JSON malformado, e política de CORS. A chamada à Groq é mockada, então os testes não exigem chave de API.

## Decisões técnicas

- **Backend como intermediário da IA:** evita expor a chave da Groq no navegador e centraliza validação, prompt e limites.
- **Feature isolada:** todo o front vive em `src/chatbot/` e entra no app por um único componente, reduzindo conflitos em trabalho em equipe.
- **Mock no front:** permitiu construir e validar a interface (loading, erro, retry, timeout) antes de o backend existir.
- **Limites duplicados (front e back):** o cliente já bloqueia mensagens longas, mas o servidor valida de novo — nunca se confia só na validação do cliente.
- **Controle de custo/tokens:** `reasoning_effort` baixo, `max_completion_tokens` de 400, histórico truncado e respostas curtas por prompt, pensando no plano gratuito da Groq.
- **Papéis restritos no DTO:** o enum `Role` só aceita `user` e `assistant`, impedindo que o cliente injete instruções `system`.

## Limitações atuais e próximos passos

- A resposta é entregue de uma vez (sem streaming).
- O assistente responde com base no conhecimento do modelo; ainda **não consulta a PokéAPI** nem usa *tool calling*.
- Não há persistência de conversas: o histórico vive no estado do componente.
- Não há rate limiting próprio no backend (depende dos limites da Groq).

Ideias de evolução: integração com a PokéAPI (com cache) para respostas baseadas em dados reais, *tool calling* para comparar Pokémon e tipos, streaming de resposta e rate limiting por IP.

## Autor

**João Victor Nascimento** — Desenvolvedor backend, estudante de Sistemas para Internet (UNIESP)

[GitHub](https://github.com/victornbjj) · [LinkedIn](https://linkedin.com/in/victornascidev)

---

*Projeto acadêmico não oficial, sem afiliação à Nintendo, Game Freak ou The Pokémon Company. Personagens e nomes pertencem aos respectivos titulares.*
