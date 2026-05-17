# n8n-sistem-TelegramBot

> Bot multimodal no Telegram criado com **n8n + OpenAI**, capaz de receber texto ou áudio e responder no mesmo formato da entrada.

---

## 📌 Visão Geral

Este repositório documenta o projeto **n8n-sistem-TelegramBot**, uma automação criada no **n8n** para implementar um assistente inteligente no Telegram, chamado **bot_aa**.

O sistema combina:

- **Telegram Bot** como canal de entrada e saída.
- **n8n** como orquestrador visual do workflow.
- **OpenAI Chat Model** para geração de respostas.
- **Transcrição de áudio** para transformar voz em texto.
- **Geração de áudio** para transformar respostas da IA em voz.
- **Switches condicionais** para separar fluxos de texto e áudio.

A principal lógica do projeto é simples:

```txt
Texto → IA → Resposta em texto
Áudio → Transcrição → IA → Geração de áudio → Resposta em áudio
```

![IMG](./sistem_n8n_bot_telegram.png)

---

## 🔐 Segurança do Workflow Exportado

O workflow público deste repositório deve usar uma versão **sanitizada** do JSON exportado pelo n8n.

Arquivo recomendado:

```txt
workflows/bot_aa_telegram_ai_PUBLIC_SANITIZED.json
```

Antes de publicar qualquer arquivo `.json` exportado do n8n, confira se ele **não contém**:

- Tokens de bot do Telegram.
- Chaves da OpenAI.
- Credenciais reais.
- IDs internos de credenciais.
- Webhook IDs privados.
- Instance IDs da sua instalação n8n.
- Dados de execução ou `pinData` com mensagens reais.

> Neste projeto, o JSON público foi preparado para manter a estrutura do workflow, mas substituir/remover informações sensíveis de credenciais e metadados internos.

---

## 🤖 Sobre o Projeto `bot_aa`

O `bot_aa` é um workflow no n8n que funciona como um assistente inteligente integrado ao Telegram.

Ele aceita dois formatos de entrada:

| Entrada do usuário | Processamento | Resposta do bot |
|---|---|---|
| Texto | Envia direto para o AI Agent | Texto |
| Áudio | Transcreve o áudio, envia para o AI Agent e gera voz | Áudio |

A característica central do projeto é o **espelhamento do formato da entrada**: o usuário recebe a resposta no mesmo tipo de mídia que enviou.

---

## 🚀 O que é o n8n?

O **n8n** é uma ferramenta de automação de workflows que permite conectar sistemas, processar dados e executar ações entre diferentes serviços por meio de uma interface visual.

Com ele é possível:

- Automatizar processos repetitivos.
- Integrar APIs e ferramentas externas.
- Criar fluxos visuais baseados em nodes.
- Processar dados em formato JSON entre etapas.
- Usar lógica condicional para criar caminhos diferentes.
- Integrar modelos de IA em automações reais.

---

## 🧠 Principais Conceitos Usados

### Workflow

É o fluxo completo de automação. No projeto, o workflow começa com uma mensagem recebida no Telegram e termina com uma resposta enviada ao usuário.

### Node

É cada bloco do n8n. Cada node executa uma função específica, como receber uma mensagem, buscar um arquivo, transcrever áudio ou enviar uma resposta.

### Trigger

É o node que inicia o workflow. Neste projeto, o `Telegram Trigger` dispara o fluxo sempre que o bot recebe uma mensagem.

### Switch

É um node de decisão. Ele funciona como um `if/else`, separando o caminho do workflow conforme uma condição.

### AI Agent

É o componente inteligente do fluxo. Ele recebe texto como entrada e gera uma resposta usando um modelo de linguagem.

### Dados JSON

Os dados trafegam entre nodes em formato estruturado. Expressões como `message.text`, `message.voice.file_id` e `message.chat.id` são usadas para acessar informações da mensagem recebida.

---

## 🏗️ Arquitetura do Workflow

```mermaid
flowchart LR
    A[Telegram Trigger] --> B{Switch: tipo de entrada}

    B -->|Áudio| C[Get a file]
    C --> D[Transcribe a recording]
    D --> E[AI Agent]

    B -->|Texto| E

    M[OpenAI Chat Model] --> E

    E --> F{Switch1: formato da resposta}

    F -->|voice.file_id existe| G[Generate audio]
    G --> H[Send an audio file]

    F -->|voice.file_id não existe| I[Send a text message]
```

---

## 🔊 Fluxo de Áudio

Quando o usuário envia um áudio no Telegram:

1. O **Telegram Trigger** recebe a mensagem.
2. O **Switch** identifica que existe `message.voice.file_id`.
3. O node **Get a file** busca o arquivo de áudio no Telegram.
4. O node **Transcribe a recording** converte o áudio em texto.
5. O **AI Agent** recebe o texto transcrito.
6. O **OpenAI Chat Model** gera uma resposta textual.
7. O **Switch1** verifica que a mensagem original era áudio.
8. O node **Generate audio** converte a resposta da IA em voz.
9. O node **Send an audio file** envia o áudio de volta ao usuário.

Fluxo conceitual:

```txt
Telegram Trigger
→ Switch
→ Get a file
→ Transcribe a recording
→ AI Agent
→ Switch1
→ Generate audio
→ Send an audio file
```

---

## 💬 Fluxo de Texto

Quando o usuário envia texto no Telegram:

1. O **Telegram Trigger** recebe a mensagem.
2. O **Switch** identifica que não existe `message.voice.file_id`.
3. A mensagem de texto é enviada diretamente ao **AI Agent**.
4. O **OpenAI Chat Model** gera uma resposta textual.
5. O **Switch1** confirma que a entrada original era texto.
6. O node **Send a text message** envia a resposta em texto ao usuário.

Fluxo conceitual:

```txt
Telegram Trigger
→ Switch
→ AI Agent
→ Switch1
→ Send a text message
```

---

## 🔀 Lógica dos Switches

O workflow usa dois nodes `Switch`.

### Primeiro Switch — entrada

Responsável por identificar se a mensagem recebida é áudio ou texto.

Condição de áudio:

```js
{{ $json.message.voice.file_id }}
```

- Se existe `message.voice.file_id`, o fluxo segue pelo caminho **Audio**.
- Se não existe `message.voice.file_id`, o fluxo segue pelo caminho **Texto**.

### Switch1 — saída

Responsável por decidir o formato final da resposta com base na mensagem original do Telegram.

Regra usada:

```js
{{ $('Telegram Trigger').item.json.message.voice.file_id }}
```

- Se `voice.file_id` existe, a resposta será enviada em **áudio**.
- Se `voice.file_id` não existe, a resposta será enviada em **texto**.

Essa separação garante que o bot responda no mesmo formato usado pelo usuário.

---

## 🧩 Nodes Utilizados

| Node | Função |
|---|---|
| `Telegram Trigger` | Recebe mensagens enviadas ao bot no Telegram |
| `Switch` | Separa o fluxo entre áudio e texto |
| `Get a file` | Busca o arquivo de áudio enviado pelo Telegram |
| `Transcribe a recording` | Transcreve áudio para texto usando OpenAI |
| `AI Agent` | Processa o texto e gera uma resposta inteligente |
| `OpenAI Chat Model` | Modelo de linguagem conectado ao AI Agent |
| `Switch1` | Decide se a resposta final será texto ou áudio |
| `Generate audio` | Converte a resposta textual em áudio |
| `Send an audio file` | Envia o áudio gerado pelo Telegram |
| `Send a text message` | Envia a resposta textual pelo Telegram |

---

## 🧠 Configuração do AI Agent

O `AI Agent` recebe sempre texto.

No workflow, a entrada do agente usa a seguinte lógica:

```js
{{ $('Telegram Trigger').item.json.message.text ?? $json.text }}
```

Isso significa:

- Se a mensagem original possui texto, usa o texto do Telegram.
- Se a entrada veio de áudio, usa o texto gerado pela transcrição.

O agente está configurado para responder de forma cordial, com respostas curtas e estilo conversacional.

Modelo usado no workflow:

```txt
gpt-4o-mini
```

Voz usada na geração de áudio:

```txt
onyx
```

---

## 📦 Workflow Exportado

O workflow público deve ficar na pasta:

```txt
workflows/
└── bot_aa_telegram_ai_PUBLIC_SANITIZED.json
```

### Como importar no n8n

1. Abra o n8n.
2. Clique em **Import workflow**.
3. Selecione o arquivo `.json`.
4. Configure suas próprias credenciais:
   - Telegram API
   - OpenAI API
5. Revise os nodes que usam credenciais.
6. Faça um teste com uma mensagem de texto.
7. Faça um teste com uma mensagem de áudio.
8. Ative o workflow apenas depois dos testes.

---

## 🧪 Exemplos de Execução

### Exemplo 1 — Entrada em texto

Usuário envia:

```txt
Explique o que é n8n
```

Fluxo executado:

```txt
Telegram Trigger
→ Switch
→ AI Agent
→ Switch1
→ Send a text message
```

Resultado:

```txt
O bot responde em texto.
```

---

### Exemplo 2 — Entrada em áudio

Usuário envia um áudio perguntando:

```txt
O que é automação?
```

Fluxo executado:

```txt
Telegram Trigger
→ Switch
→ Get a file
→ Transcribe a recording
→ AI Agent
→ Switch1
→ Generate audio
→ Send an audio file
```

Resultado:

```txt
O bot responde com um áudio.
```

---

## 📁 Estrutura Recomendada do Repositório

```txt
n8n-sistem-TelegramBot/
├── README.md
├── workflows/
│   └── bot_aa_telegram_ai_PUBLIC_SANITIZED.json
├── docs/
│   └── architecture.md
├── examples/
│   ├── text-flow.md
│   └── audio-flow.md
├── assets/
│   ├── workflow-overview.png
│   └── demo-bot-aa.gif
└── notes/
    └── n8n-concepts.md
```

| Caminho | Finalidade |
|---|---|
| `README.md` | Documentação principal do projeto |
| `workflows/` | Exportações `.json` do n8n |
| `docs/` | Documentação complementar |
| `examples/` | Exemplos de uso e testes |
| `assets/` | Prints, diagramas e GIFs |
| `notes/` | Anotações de estudo |

---

## ✅ Checklist antes de publicar no GitHub

Antes de fazer commit:

- [ ] Usar apenas o arquivo JSON sanitizado.
- [ ] Remover tokens, chaves e credenciais reais.
- [ ] Verificar se não há `pinData` com dados de usuários.
- [ ] Remover `webhookId`, `instanceId`, `versionId` e IDs internos desnecessários.
- [ ] Manter o workflow como `active: false`.
- [ ] Adicionar instruções para configurar credenciais próprias.
- [ ] Testar a importação do JSON em outro ambiente n8n.

---

## ✅ Conclusão

O projeto **n8n-sistem-TelegramBot** demonstra como o n8n pode orquestrar automações inteligentes conectando Telegram, OpenAI, transcrição de áudio, geração de voz e lógica condicional.

O `bot_aa` é um exemplo prático de **automação multimodal com IA**, permitindo que um usuário converse com um bot por texto ou voz e receba respostas no mesmo formato da entrada.

---

> Projeto desenvolvido com n8n, Telegram Bot API e OpenAI.
