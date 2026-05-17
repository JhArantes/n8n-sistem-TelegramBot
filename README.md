# n8n-sistem-TelegramBot

> Automação inteligente com Telegram, OpenAI e n8n — respondendo no mesmo formato da entrada.

---

## 📌 Visão Geral

Este repositório documenta o projeto **n8n-sistem-TelegramBot**, uma automação criada no **n8n** que implementa um assistente inteligente no Telegram chamado **bot_aa**.

O sistema combina automação visual, inteligência artificial, transcrição de áudio, geração de voz e roteamento condicional para entregar uma experiência multimodal: o bot identifica se a mensagem recebida é texto ou áudio e responde **sempre no mesmo formato da entrada**.

---

## 🤖 Sobre o Projeto `bot_aa`

![IMG](./sistem_n8n_bot_telegram.png)


O `bot_aa` é um **workflow criado no n8n** que funciona como um assistente inteligente integrado ao Telegram.

Ele aceita dois formatos de entrada:

- **Mensagens de texto** → o bot processa com IA e responde em texto.
- **Mensagens de áudio** → o bot transcreve, processa com IA, converte a resposta em áudio e responde em áudio.

Essa lógica de espelhamento de formato é a característica central do projeto: a resposta sempre reflete o meio pelo qual o usuário se comunicou.

---

## 🚀 O que é o n8n?

O **n8n** é uma ferramenta open-source de automação de workflows que permite conectar sistemas, processar dados e executar ações entre diferentes serviços por meio de uma interface visual.

Com o n8n é possível:

- Automatizar processos repetitivos sem escrever código do zero.
- Integrar APIs, serviços SaaS, bancos de dados, plataformas de mensagens e ferramentas de IA.
- Criar fluxos visuais onde cada etapa recebe, transforma e repassa dados para a próxima.
- Orquestrar dados entre serviços que normalmente não se comunicam.
- Adicionar lógica condicional, loops, tratamento de erros e chamadas a modelos de linguagem.

O n8n segue uma abordagem **low-code**: é possível construir automações sofisticadas de forma visual, mas também permite expressões customizadas, código JavaScript e integração direta com APIs para cenários avançados.

---

## 🧠 Principais Conceitos do n8n

### Workflow
Um workflow é o fluxo de automação completo. Ele é composto por etapas conectadas que recebem, transformam e enviam dados. No n8n, cada workflow representa uma automação independente com seu próprio gatilho e sequência de ações.

### Node
Um node é a unidade básica de execução dentro de um workflow. Cada node realiza uma função específica: iniciar o fluxo, buscar dados, chamar uma API, transformar informações, enviar mensagens ou executar lógica condicional.

### Trigger
O trigger é o node que inicia um workflow. Ele reage a eventos externos — como uma mensagem recebida, uma requisição HTTP, um agendamento ou um webhook — e dispara a execução do fluxo.

### Switch
O Switch é um node de decisão condicional. Ele analisa os dados recebidos e direciona o fluxo para caminhos diferentes com base em regras, campos ou valores. É o equivalente visual de um `if/else` dentro da automação.

### Integração
Integrações são as conexões entre o n8n e serviços externos. O n8n suporta centenas de integrações nativas com plataformas como Telegram, Slack, Gmail, Google Sheets, bancos de dados, APIs REST e serviços de IA.

### Execução
A execução representa o processamento completo de um workflow a partir do trigger. Cada vez que o trigger é acionado, uma nova execução é iniciada e os nodes são processados conforme as conexões e regras definidas.

### Dados JSON
Os dados trafegam entre os nodes em formato estruturado, semelhante a JSON. Cada node pode acessar campos da entrada anterior, transformá-los e repassar o resultado ao próximo node.

### API
APIs permitem que o n8n se comunique com sistemas externos para buscar, enviar, atualizar ou processar informações. O node **HTTP Request** permite fazer chamadas a qualquer API usando métodos como GET, POST, PUT e DELETE.

### Automação
Automação no n8n significa substituir ações manuais e repetitivas por fluxos configurados que executam essas ações automaticamente com base em eventos e regras.

### AI Agent
O AI Agent é um node especial do n8n que integra um modelo de linguagem ao workflow. Ele recebe texto como entrada, processa o contexto e gera respostas inteligentes usando um LLM conectado — como o OpenAI Chat Model.

---

## 🏗️ Arquitetura do Workflow

```
        Telegram Trigger
               ↓
             Switch
          ┌────┴────┐
          ↓         ↓
        Áudio      Texto
          ↓         ↓
       Get File   AI Agent
          ↓         ↓
      Transcribe  Switch1
          ↓         ↓
       AI Agent   Send Text Message
          ↓
        Switch1
          ↓
      Generate Audio
          ↓
      Send Audio File
```

O workflow começa sempre no **Telegram Trigger**, que recebe qualquer mensagem enviada ao bot. O primeiro **Switch** identifica o tipo de entrada e divide o fluxo em dois caminhos independentes. Ambos os caminhos convergem no **AI Agent**, que processa a entrada em texto. Depois do AI Agent, o **Switch1** decide o formato final da resposta e direciona para o node de envio adequado.

---

## 🔊 Fluxo de Áudio

Quando o usuário envia uma mensagem de voz, o seguinte fluxo é executado:

1. O usuário envia um áudio no Telegram.
2. O **Telegram Trigger** recebe a mensagem com o arquivo de voz.
3. O **Switch** identifica que a entrada contém um arquivo de áudio.
4. O **Get a file** busca o arquivo de áudio enviado pelo usuário na API do Telegram.
5. O **Transcribe a recording** converte o áudio em texto usando o serviço de transcrição da OpenAI.
6. O **AI Agent** recebe o texto transcrito e gera uma resposta inteligente.
7. O **OpenAI Chat Model** processa o contexto e produz a resposta textual.
8. O **Switch1** verifica que a mensagem original era um áudio (`voice.file_id` presente).
9. O **Generate audio** converte a resposta textual em um arquivo de áudio usando a OpenAI.
10. O **Send an audio file** envia o áudio gerado de volta ao usuário no Telegram.

---

## 💬 Fluxo de Texto

Quando o usuário envia uma mensagem de texto, o seguinte fluxo é executado:

1. O usuário envia uma mensagem de texto no Telegram.
2. O **Telegram Trigger** recebe a mensagem.
3. O **Switch** identifica que a entrada é uma mensagem de texto.
4. O texto é enviado diretamente ao **AI Agent**.
5. O **OpenAI Chat Model** gera a resposta textual.
6. O **Switch1** verifica que a mensagem original não possui `voice.file_id`.
7. O **Send a text message** envia a resposta em texto ao usuário no Telegram.

---

## 🔀 Lógica dos Switches

O workflow utiliza dois nodes Switch com funções distintas.

### Switch — Roteamento de entrada

O primeiro Switch é responsável por separar o fluxo inicial com base no tipo de mensagem recebida. Ele verifica se a mensagem contém um arquivo de áudio ou é uma mensagem de texto simples e direciona o processamento para o caminho correto.

### Switch1 — Roteamento de saída

O Switch1 é responsável por decidir o **formato final da resposta**. Ele não analisa a saída do AI Agent, mas sim a mensagem original recebida pelo Telegram. A regra usada é:

```js
{{ $('Telegram Trigger').item.json.message.voice.file_id }}
```

**Interpretação:**

- Se `voice.file_id` **existe** → a mensagem original era um áudio → a resposta será enviada como **áudio**.
- Se `voice.file_id` **não existe** → a mensagem original era texto → a resposta será enviada como **texto**.

Essa lógica garante que o bot espelhe o formato de comunicação do usuário, independentemente do conteúdo gerado pelo AI Agent.

---

## 🧩 Nodes Utilizados

| Node | Função no projeto |
|---|---|
| **Telegram Trigger** | Recebe mensagens enviadas pelo usuário no Telegram |
| **Switch** | Separa o fluxo entre entradas de áudio e texto |
| **Get a file** | Busca o arquivo de áudio enviado pelo usuário via API do Telegram |
| **Transcribe a recording** | Transcreve o áudio recebido para texto usando OpenAI |
| **AI Agent** | Processa a entrada textual com inteligência artificial |
| **OpenAI Chat Model** | Modelo de linguagem conectado ao AI Agent para geração de respostas |
| **Switch1** | Decide se a resposta final será enviada como texto ou áudio |
| **Generate audio** | Converte a resposta textual do AI Agent em áudio usando OpenAI |
| **Send an audio file** | Envia o arquivo de áudio gerado ao usuário no Telegram |
| **Send a text message** | Envia a resposta em texto ao usuário no Telegram |

---

## 🧠 Papel do AI Agent

O **AI Agent** é o núcleo inteligente do workflow `bot_aa`. Toda a lógica de processamento de linguagem natural passa por ele.

Características fundamentais do AI Agent neste projeto:

- Ele **sempre recebe texto** como entrada, independentemente do formato original da mensagem.
- Para entradas em **texto**: recebe diretamente a mensagem enviada pelo usuário no Telegram.
- Para entradas em **áudio**: recebe o texto gerado pela transcrição do arquivo de voz.
- Ele gera uma **resposta textual** que será roteada pelo Switch1.
- A resposta pode ser enviada como texto ou transformada em áudio pelo node Generate audio.

O AI Agent utiliza o **OpenAI Chat Model** como motor de linguagem, o que garante respostas coerentes, contextualizadas e em linguagem natural.

---

## 🔗 Integrações Utilizadas

O projeto `bot_aa` integra as seguintes ferramentas, orquestradas pelo n8n:

| Integração | Papel no projeto |
|---|---|
| **Telegram** | Canal de entrada e saída de mensagens (texto e áudio) |
| **n8n** | Orquestrador central de toda a automação |
| **OpenAI Chat Model** | Geração de respostas inteligentes via LLM |
| **Transcrição de áudio** | Conversão de mensagens de voz em texto (via OpenAI Whisper) |
| **Geração de áudio** | Conversão da resposta textual em voz (via OpenAI TTS) |
| **AI Agent** | Componente inteligente que centraliza o processamento da entrada |

O **n8n** atua como o orquestrador entre todas essas ferramentas: recebe eventos do Telegram, coordena as chamadas à OpenAI, aplica lógica condicional e devolve a resposta no formato correto.

---

## 📦 Exemplos Conceituais de Execução

### Exemplo 1 — Entrada em texto

> Usuário envia: *"Explique o que é n8n"*

```
Telegram Trigger
       ↓
     Switch  (identifica: texto)
       ↓
    AI Agent  (recebe: "Explique o que é n8n")
       ↓
    Switch1  (voice.file_id ausente → texto)
       ↓
Send a text message
```

**Resultado:** o bot responde com uma mensagem de texto explicando o que é o n8n.

---

### Exemplo 2 — Entrada em áudio

> Usuário envia um áudio perguntando: *"O que é automação?"*

```
Telegram Trigger
       ↓
     Switch  (identifica: áudio)
       ↓
    Get a file  (busca o arquivo de voz)
       ↓
Transcribe a recording  (converte áudio → "O que é automação?")
       ↓
    AI Agent  (recebe: "O que é automação?")
       ↓
    Switch1  (voice.file_id presente → áudio)
       ↓
 Generate audio  (converte resposta textual em voz)
       ↓
 Send an audio file
```

**Resultado:** o bot responde com um arquivo de áudio contendo a resposta gerada pela IA.

---

## 📁 Estrutura Sugerida do Repositório

```
n8n-sistem-TelegramBot/
├── README.md          # Documentação principal do projeto
├── docs/              # Documentação complementar e notas teóricas
├── workflows/         # Arquivos exportados do n8n (.json)
├── examples/          # Exemplos de uso e testes do bot
├── notes/             # Anotações de estudo e referências
└── assets/            # Imagens, diagramas e prints do workflow
```

- `README.md` — documentação principal do projeto.
- `docs/` — documentação complementar sobre conceitos do n8n.
- `workflows/` — arquivos exportados do n8n para importação e reuso.
- `examples/` — exemplos de interações e testes com o bot.
- `notes/` — anotações de estudo, referências e aprendizados.
- `assets/` — imagens, diagramas e capturas de tela do workflow no n8n.

---

## ✅ Conclusão

O projeto **n8n-sistem-TelegramBot** demonstra na prática como o **n8n** pode ser usado para orquestrar automações inteligentes que combinam múltiplas ferramentas e formatos de comunicação.

Por meio de um workflow visual e bem estruturado, o `bot_aa` conecta o **Telegram** como canal de comunicação, a **OpenAI** como motor de inteligência e síntese de voz, e o **n8n** como orquestrador central de toda a lógica — incluindo transcrição de áudio, geração de resposta e roteamento condicional por formato.

O resultado é um **assistente multimodal** capaz de compreender e responder tanto em texto quanto em voz, adaptando-se automaticamente ao formato escolhido pelo usuário.

O `bot_aa` é um exemplo concreto de como automação, IA e integração de serviços podem ser combinadas de forma elegante e funcional para criar experiências inteligentes em canais de mensageria — sem a necessidade de uma infraestrutura complexa ou código extenso.

---

> Projeto desenvolvido com [n8n](https://n8n.io) · Powered by [OpenAI](https://openai.com) · Canal via [Telegram Bot API](https://core.telegram.org/bots/api)
