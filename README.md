# AgendeAkiAI — agente de descoberta e agendamento de serviços de beleza

🇧🇷 Português | [🇺🇸 English](README.en.md)

> Prova de conceito de um agente que entende um pedido em linguagem natural ("quero me arrumar para um casamento no Centro até R$ 150"), encontra opções compatíveis, consulta as regras do negócio e **só agenda com autorização explícita do cliente**.

---

## Sumário

1. [Objetivo](#1-objetivo)
2. [Requisitos](#2-requisitos)
3. [Tecnologias e bibliotecas](#3-tecnologias-e-bibliotecas)
4. [Arquitetura em resumo](#4-arquitetura-em-resumo)
5. [Estrutura de pastas e arquivos](#5-estrutura-de-pastas-e-arquivos)
6. [Como funciona cada arquivo](#6-como-funciona-cada-arquivo)
7. [Como executar](#7-como-executar)
8. [Documentação complementar](#8-documentação-complementar)
9. [Grupo](#9-grupo)

---

## 1. Objetivo

Hoje, quem procura um serviço de beleza para uma ocasião específica precisa combinar manualmente **ocasião, estilo, orçamento, localização e disponibilidade** navegando por vários filtros, comparando resultados e recomeçando a busca quando a combinação não existe.

O **AgendeAkiAI** resolve esse problema com um agente que:

- recebe um pedido em **texto livre**;
- extrai filtros (serviço, estilo, bairro, orçamento) e consulta o catálogo de opções;
- busca as **regras do negócio** (cancelamento, remarcação etc.) em documentos Markdown versionados (RAG lexical);
- considera o histórico e as preferências do cliente, mas faz o **pedido atual prevalecer**;
- apresenta até três opções e **pausa para aprovação humana** antes de qualquer escrita;
- registra o agendamento de forma **idempotente** e no máximo uma vez por execução;
- responde sempre com um **contrato Pydantic** (`resultado`, `fontes`, `suficiente`).

Princípio central do projeto: **o modelo de linguagem nunca decide uma ação**. Todas as bifurcações do fluxo, preços, horários e escritas são regras em código; o modelo (Gemini, opcional) apenas redige textos e sugere serviços de um catálogo fechado, e tudo o que ele produz é validado.

> Os salões, preços, horários e clientes do modo padrão são **simulados**. O modo padrão roda 100% local, sem chamar nenhuma API de modelo.

---

## 2. Requisitos

### 2.1 Requisitos funcionais (RF)

| ID | Requisito | Onde é atendido |
|---|---|---|
| RF01 | Receber um pedido em texto livre com o identificador do cliente e da conversa, rejeitando campos vazios ou extras | `contratos.py`, nó `validar_entrada` |
| RF02 | Extrair os filtros do pedido (serviço, estilo, bairro e orçamento) e perguntar apenas pelo filtro que impede a busca | `grafo.py` |
| RF03 | Consultar o histórico e as preferências do cliente; se o cliente não existir, seguir sem personalização | `tools.py`, `memoria.py`, nó `consultar_contexto` |
| RF04 | Fazer o pedido atual prevalecer sobre o histórico e a memória, informando essa priorização | `grafo.py` |
| RF05 | Buscar opções compatíveis e apresentar até três, com serviço, profissional, salão, horário e preço | `tools.py`, `agendeaki_api.py`, nó `consultar_fontes` |
| RF06 | Responder dúvidas sobre regras do negócio (cancelamento, remarcação, exceções) citando a fonte, sem usar regras revogadas | `recuperacao.py`, `dados/corpus/` |
| RF07 | Recusar sem inventar e encaminhar à operação humana os temas sem regra aprovada (atraso, falta, alergia, lembrete) e os pedidos fora de escopo | `grafo.py`, `conversa.py` |
| RF08 | Pausar para aprovação humana antes de qualquer escrita, permitindo aprovar, rejeitar ou trocar por outra opção já consultada; a aprovação expira em 15 minutos | nós `preparar_aprovacao` e `aprovar_agendamento` |
| RF09 | Registrar o agendamento com chave de idempotência e no máximo uma escrita por execução | `controles.py` (controle 2), nó `registrar_agendamento` |
| RF10 | Retomar uma conversa pausada em outro processo, pelo identificador da conversa | `SqliteSaver` em `grafo.py` |
| RF11 | No modo conversa, localizar o salão mais próximo, recomendar serviços do catálogo, oferecer dia e horário e agendar em lote **somente após pedido explícito** do cliente | `conversa.py`, `controles.py` (controles 3b e 5) |
| RF12 | Memorizar apenas preferências declaradas explicitamente ("prefiro", "gosto") e episódios curtos | `memoria.py` |
| RF13 | Apagar, sob comando, todos os dados locais de um cliente (memória, checkpoints, logs e traces) | `esquecer.py` |
| RF14 | Integrar com o backend real do AgendeAki (login, salões próximos, serviços, horários e criação em lote) | `agendeaki_api.py` |
| RF15 | Responder sempre no contrato estruturado (`resultado`, `fontes`, `suficiente`) | `contratos.py` |

### 2.2 Requisitos não funcionais (RNF)

| ID | Categoria | Requisito |
|---|---|---|
| RNF01 | Segurança | Toda decisão de fluxo e toda escrita são regras em código, com falha fechada (*fail-closed*); o modelo nunca decide uma aresta nem grava dados (controles 1 a 5, cada um com teste) |
| RNF02 | Privacidade | A memória bloqueia e-mail, telefone, documento, credencial e instruções injetadas; credenciais e token ficam só em memória; `.env` fica fora do Git; URLs fora da máquina local exigem `https://` |
| RNF03 | Custo | O modo padrão custa US$ 0; no Gemini, teto de US$ 0,01 e 4.000 tokens por chamada e de US$ 0,20 por rodada de avaliação de prompt |
| RNF04 | Desempenho e limites | No grafo, cada execução tem no máximo 8 passos e 30 segundos |
| RNF05 | Observabilidade | Cada execução gera traces OpenTelemetry (convenções GenAI) com a versão do sistema; SLO de qualidade com alvo de 90% |
| RNF06 | Governança | O interruptor `AGENTE_SUSPENSO=1` desliga o agente sem alterar o código |
| RNF07 | Reprodutibilidade | Dependências fixadas (com hashes no `.lock`); logs registram commit e hash do código; prompts versionados com SHA-256 |
| RNF08 | Testabilidade | Tudo roda offline (API mock e salão simulado); 80 testes automatizados e suíte de 38 casos com linha de base |
| RNF09 | Manutenibilidade | A camada de ferramentas isola a fonte de dados: trocar mock por backend real não altera o grafo |
| RNF10 | Portabilidade | Python 3.11+ em Linux, macOS e Windows (no Windows, com `tzdata`) |
| RNF11 | Localização | Interação em português brasileiro, valores em R$ e fuso `America/Sao_Paulo` |

### 2.3 Requisitos de ambiente

Python 3.11+, Git e, opcionalmente, uma chave do Gemini e o backend do AgendeAki. Detalhes em [Pré-requisitos](#71-pré-requisitos).

---

## 3. Tecnologias e bibliotecas

**Linguagem:** Python 3.11+ (desenvolvido e testado com Python 3.12).

### Bibliotecas principais (`requirements.txt`)

| Biblioteca | Versão | Para que é usada |
|---|---|---|
| [LangGraph](https://github.com/langchain-ai/langgraph) (`langgraph`) | 1.2.12 | Orquestra o agente como um grafo de estados, com arestas condicionais e `interrupt` para aprovação humana |
| `langgraph-checkpoint-sqlite` | 3.1.1 | Checkpointer `SqliteSaver`: salva o estado da conversa para pausar e retomar em outro processo |
| `langchain-core` | 1.6.6 | Base exigida pelo LangGraph |
| [Pydantic](https://docs.pydantic.dev/) (`pydantic`) | 2.13.5 | Contratos de entrada/saída (`EntradaAgente`, `SaidaAgente`) e saída estruturada do modelo |
| `google-genai` | 2.31.0 | SDK do Gemini, usado apenas em `MODO=gemini` (redação final, recomendação e juiz LLM) |
| `python-dotenv` | 1.2.2 | Carrega as configurações do arquivo `.env` |
| `opentelemetry-api` / `opentelemetry-sdk` | 1.45.2 | Traces com convenções GenAI (`invoke_agent`, `execute_tool`, `chat`) exportados em JSONL |
| `httpx` | 0.28.1 | Tratamento de erros HTTP nas chamadas ao modelo durante as avaliações |
| `pytest` | 9.2.0 | Testes automatizados dos controles de segurança e do modo conversa |

As demais entradas do `requirements.txt` são dependências transitivas fixadas (por exemplo `aiosqlite`, `orjson`, `ormsgpack`, `tenacity`, `langsmith`). O `requirements.lock` contém as mesmas dependências **com hashes**, para instalação reprodutível.

### Biblioteca padrão do Python (sem dependências extras)

- `http.server` — API mock HTTP;
- `urllib` — cliente HTTP das ferramentas (mock e backend real);
- `sqlite3` — leitura/remoção de checkpoints;
- `zoneinfo` — fuso `America/Sao_Paulo` (no Windows requer o pacote `tzdata`, veja [Como executar](#7-como-executar));
- `argparse`, `json`, `hashlib`, `unicodedata`, `re`, `getpass`.

---

## 4. Arquitetura em resumo

O projeto tem **dois modos de interação**, que compartilham ferramentas, controles e telemetria:

**1. Modo de um comando (grafo LangGraph)** — `src/grafo.py`

```text
validar_entrada → consultar_contexto → decidir_proxima_acao ─┬─→ consultar_fontes ──┐
                                            ▲                │                      │
                                            └────────────────┼──────────────────────┘
                                                             ├─→ preparar_aprovacao → aprovar_agendamento (PAUSA HUMANA)
                                                             │                         ├─ aprovar/editar → registrar_agendamento ─┐
                                                             │                         └─ rejeitar/expirou ───────────────────────┤
                                                             └──────────────────────────────────────────────────────→ finalizar → FIM
```

**2. Modo conversa (`--chat`)** — `src/conversa.py`

Chat de vários turnos no terminal: ocasião → salão mais próximo → serviços recomendados → dia e horário → agendamento **somente quando o cliente pede explicitamente** ("pode agendar", "confirmo"). "Gostei" ou "ok" não agendam; "não agende" desfaz o pedido.

**Fontes de dados intercambiáveis:**

| Fonte | Classe | Uso |
|---|---|---|
| API mock local (`127.0.0.1:8765`) | `ApiTools` (`src/tools.py`) | Padrão do modo de um comando, demo e evals |
| Salão simulado em memória | `SalaoSimulado` (`src/salao_simulado.py`) | Padrão do modo conversa, testes e evals |
| Backend real do AgendeAki | `AgendeAkiApiTools` (`src/agendeaki_api.py`) | `--backend agendeaki` (leitura no grafo; criação de agendamentos só no modo conversa) |

Detalhes completos em [docs/arquitetura.md](docs/arquitetura.md).

---

## 5. Estrutura de pastas e arquivos

```text
bot-agendeakiai/
├── README.md                  # Este arquivo (pt-BR)
├── README.en.md               # Versão em inglês
├── .env.example               # Modelo de configuração (copiar para .env)
├── .gitignore
├── requirements.txt           # Dependências fixadas
├── requirements.lock          # Dependências com hashes (instalação reprodutível)
├── conferir_grafo.py          # Imprime nós e arestas do grafo compilado
│
├── src/                       # Código do agente
│   ├── main.py                # CLI: ponto de entrada (grafo e --chat)
│   ├── grafo.py               # Grafo LangGraph: estado, nós, rotas, pausa humana, checkpoint
│   ├── conversa.py            # Modo conversa (vários turnos)
│   ├── contratos.py           # Contratos Pydantic de entrada e saída
│   ├── controles.py           # Controles de segurança aplicados em código
│   ├── tools.py               # Ferramentas HTTP contra a API mock
│   ├── mock_api.py            # API HTTP simulada
│   ├── agendeaki_api.py       # Cliente do backend real do AgendeAki
│   ├── salao_simulado.py      # Salão em memória para o modo conversa
│   ├── recuperacao.py         # RAG lexical sobre o corpus de regras
│   ├── memoria.py             # Memória JSON de episódios e preferências
│   ├── esquecer.py            # Remoção dos dados de um cliente
│   ├── modelo.py              # Chamadas opcionais ao Gemini
│   ├── telemetria.py          # Traces OpenTelemetry em JSONL
│   ├── versao.py              # Versão do sistema
│   ├── demo.py                # Roda 10 cenários e grava logs
│   ├── verificar.py           # Confere os logs da demo
│   ├── verificar_checkpoint.py# Confere pausa/retomada entre processos
│   ├── verificar_memoria.py   # Confere a remoção integral de dados
│   ├── demo_reducer.py        # Experimento: reducer do LangGraph
│   ├── demo_revogado.py       # Experimento: curadoria de documento revogado
│   ├── avaliar_prompt.py      # Avaliação do prompt com Gemini
│   ├── avaliar_rag.py         # Avaliação da recuperação de regras
│   ├── avaliar_registro.py    # Avaliação da extração de filtros + consulta
│   └── prompts/
│       ├── agente-v1.txt          # Prompt da redação final
│       ├── recomendacao-v1.txt    # Prompt de recomendação de serviços
│       └── memoria-procedural.txt # Memória procedural (revisada por humanos)
│
├── dados/                     # Dados simulados, corpus e resultados
│   ├── catalogo.json              # Clientes, histórico e opções da API mock
│   ├── salao_simulado.json        # Salão fictício do modo conversa
│   ├── corpus/
│   │   ├── regras-vigentes.md     # Regras do negócio em vigor
│   │   └── regras-revogada.md     # Regra antiga (status: revogada)
│   ├── perguntas-rag.json         # Perguntas de avaliação do RAG/prompt
│   ├── perguntas-registro.json    # Perguntas de avaliação da consulta estruturada
│   ├── casos-avaliacao.json       # Expectativas dos 10 cenários da demo
│   └── resultado-avaliacao-*.json # Resultados das avaliações
│   # gerados localmente (ignorados pelo Git): memoria.json, checkpoints.sqlite
│
├── evals/                     # Suíte de avaliação
│   ├── rodar.py               # Executa o golden dataset
│   ├── dataset.jsonl          # Golden dataset (38 casos)
│   ├── comparar.py            # Compara duas rodadas por classe
│   ├── metricas.py            # Métricas e SLI sobre os traces
│   ├── juiz.py                # Juiz LLM de fidelidade
│   ├── rubrica-fidelidade-v1.txt
│   ├── juiz_amostra.json / juiz_resultado.json
│   └── resultados/            # Rodadas versionadas (resultado.json + traces.jsonl)
│
├── tests/
│   ├── test_controles.py      # Testes dos controles de segurança
│   └── test_conversa.py       # Testes do modo conversa
│
├── logs/                      # Logs reproduzíveis dos 10 cenários da demo
├── docs/                      # Case, arquitetura, decisões e evidências
└── instructions/              # Enunciados das entregas da disciplina
```

---

## 6. Como funciona cada arquivo

### 6.1 Raiz

| Arquivo | Como funciona | Por que é importante |
|---|---|---|
| `.env.example` | Lista todas as variáveis de ambiente aceitas (Gemini, backend real, coordenadas, suspensão, traces, versão) | Documenta a configuração sem expor segredos; o `.env` real é ignorado pelo Git |
| `requirements.txt` / `requirements.lock` | Versões exatas das dependências; o `.lock` acrescenta hashes | Garante que o ambiente seja reproduzível |
| `conferir_grafo.py` | Importa o mesmo objeto `GRAFO` usado em produção e imprime nós e arestas (marcando as condicionais) | Prova que o desenho documentado é o grafo que realmente roda |

### 6.2 Núcleo do agente (`src/`)

| Arquivo | Como funciona | Por que é importante |
|---|---|---|
| `main.py` | CLI com `argparse`. Carrega o `.env`, escolhe a fonte de dados (`--backend mock` ou `agendeaki`), autentica no backend real quando preciso e executa o grafo (`--message`, `--retomar`, `--editar-opcao-id`) ou o chat (`--chat`) | Ponto de entrada único do sistema |
| `grafo.py` | Define o `TypedDict` de estado, os nós (`validar_entrada`, `consultar_contexto`, `decidir_proxima_acao`, `consultar_fontes`, `preparar_aprovacao`, `aprovar_agendamento`, `registrar_agendamento`, `finalizar`), as arestas condicionais, o `interrupt` de aprovação (expira em 15 min), o limite de passos/tempo e o `SqliteSaver` em `dados/checkpoints.sqlite` | É o "cérebro" do modo de um comando: toda decisão é regra em código, e a pausa humana sobrevive entre processos |
| `conversa.py` | Classe `Conversa`, que guarda estado entre turnos. Extrai data (`hoje`, `amanhã`, dia da semana, `dd/mm`) e hora, localiza o salão mais próximo, recomenda serviços (por regras ou Gemini), lista horários que cabem em sequência e grava o lote | Entrega a experiência de chat completa, com o controle 5 impedindo agendamento sem pedido explícito |
| `contratos.py` | Modelos Pydantic `EntradaAgente` (texto, cliente, conversa, campos não vazios, sem extras) e `SaidaAgente` (`resultado`, `fontes`, `suficiente`) | Fixa o contrato de I/O e rejeita entradas inválidas logo no início |
| `controles.py` | Controles fail-closed: **2** escrita só com aprovação, opção consultada e no máximo uma vez; **3** a redação do modelo não pode introduzir id, preço ou confirmação inexistentes; **3b** recomendação só com ids do catálogo; **5** no chat, só agenda com pedido explícito, data/horário válidos e itens do catálogo | Segurança fora do prompt: mesmo que o modelo erre ou sofra injeção, o código bloqueia. Cada controle tem teste |
| `tools.py` | `ApiTools`: `consultar_historico`, `buscar_opcoes` e `confirmar_agendamento` (com chave de idempotência) sobre HTTP | Fronteira estável entre o agente e a API; troca-se o backend sem mexer no grafo |
| `mock_api.py` | Servidor `ThreadingHTTPServer` com `/saude`, histórico, `/api/clientes/opcoes` e criação de agendamento, lendo `dados/catalogo.json` | Permite rodar e testar tudo localmente simulando o backend Express |
| `agendeaki_api.py` | `AgendeAkiApiTools`: login/logout, salões próximos, serviços, horários e criação em lote (`POST /api/clientes/agendamentos/lote`). Valida a URL (exige `https://` fora da máquina local) e marca cada reserva com "Agendamento usando AgendeAkiAI" | Integração com o sistema real, mantendo credenciais só em memória |
| `salao_simulado.py` | `SalaoSimulado`: mesma interface do backend real para o chat, com dados de `dados/salao_simulado.json` e janela de 60 dias | Testes e evals do modo conversa sem rede nem conta real |
| `recuperacao.py` | Busca lexical: normaliza acentos, remove palavras comuns, aplica raízes simples e pontua seções dos `.md` do corpus, ignorando documentos com `status: revogada` | Responde regras do negócio com fonte citável, sem embeddings |
| `memoria.py` | Memória JSON de episódios e preferências declaradas; recuperação por similaridade Jaccard; bloqueia e-mail, telefone, documento, credencial e instruções injetadas (controle 1); gravação idempotente | Personaliza sem guardar dados sensíveis |
| `esquecer.py` | Remove de um cliente: preferências, episódios, checkpoints, logs e traces (`--confirmar` obrigatório) | Atende ao direito de esquecimento |
| `modelo.py` | `responder_com_gemini` (redação final) e `recomendar_servicos` (saída estruturada Pydantic). Teto local de US$ 0,01 e 4.000 tokens por chamada | Uso opcional e controlado do LLM, com custo limitado |
| `telemetria.py` | `TracerProvider` do OpenTelemetry com um exportador próprio que grava um span por linha em `logs/traces.jsonl` (ou `TRACES_ARQUIVO`) | Observabilidade: cada execução é auditável e alimenta as métricas |
| `versao.py` | Constante `VERSAO_SISTEMA` (atual `3.2.0`), sobrescrevível pelo ambiente | Toda execução e trace ficam rotulados com a versão |
| `prompts/agente-v1.txt` | Prompt zero-shot da redação final (v2.0.0); seu SHA-256 é registrado em cada execução | Versiona o comportamento do modelo |
| `prompts/recomendacao-v1.txt` | Prompt de recomendação com catálogo fechado e contrato JSON | Restringe o modelo aos serviços existentes |
| `prompts/memoria-procedural.txt` | Instruções "como fazer", escritas por revisão humana, nunca pelo agente | Memória procedural sem dados de clientes |

### 6.3 Scripts de verificação, experimentos e avaliação (`src/`)

| Arquivo | O que faz |
|---|---|
| `demo.py` | Sobe a API mock na porta 8765, executa 10 cenários (caso simples, divergência, cliente inexistente, só comparar, fora do corpus, aprovação editada, incompleta, ambígua, fora de escopo, aprovação expirada) e grava `logs/*.json` com commit e hash do código |
| `verificar.py` | Confere nos logs o contrato de saída, as escritas esperadas e o limite de uma escrita |
| `verificar_checkpoint.py` | Pausa o grafo em um processo e retoma em outro, provando que o checkpoint persiste |
| `verificar_memoria.py` | Grava dados de um cliente temporário e verifica que `esquecer` remove tudo |
| `demo_reducer.py` | Demonstra a diferença entre campo com reducer (`operator.add`) e sem reducer em ramos paralelos |
| `demo_revogado.py` | Mostra o que a busca devolveria se a regra revogada não fosse marcada (usa uma cópia temporária do corpus) |
| `avaliar_rag.py` | Mede a recuperação lexical nas perguntas de `dados/perguntas-rag.json` |
| `avaliar_registro.py` | Mede a extração de filtros e a consulta estruturada nas perguntas de `dados/perguntas-registro.json` |
| `avaliar_prompt.py` | Compara a redação do Gemini com e sem uma frase do prompt (teto de US$ 0,20, retomável) |

### 6.4 Dados (`dados/`)

| Arquivo | Papel |
|---|---|
| `catalogo.json` | Clientes fictícios, preferências, histórico e opções (salão, serviço, profissional, preço, horário) da API mock |
| `salao_simulado.json` | Salão, serviços e agenda fictícios do modo conversa |
| `corpus/regras-vigentes.md` | Regras atuais (ex.: cancelamento a qualquer momento, sem custo) — fonte de verdade do RAG |
| `corpus/regras-revogada.md` | Regra antiga de 48 h, mantida com `status: revogada` para provar a curadoria |
| `perguntas-*.json`, `casos-avaliacao.json` | Entradas e expectativas das avaliações |
| `resultado-avaliacao-*.json` | Resultados registrados das avaliações (evidência) |

### 6.5 Avaliação (`evals/`) e testes (`tests/`)

| Arquivo | Papel |
|---|---|
| `rodar.py` | Executa os 38 casos do `dataset.jsonl` contra o grafo e o modo conversa, sempre em ambiente isolado (`MODO=mock`, mock em memória); `--sem-controles` gera a linha de base |
| `dataset.jsonl` | Golden dataset v1.1.0 (inclui 11 casos `conv-*` do modo conversa) |
| `comparar.py` | Tabela de acerto por classe entre duas rodadas |
| `metricas.py` | Latência (percentis), motivos de término e SLI do SLO de qualidade (alvo 90%) a partir dos traces |
| `juiz.py` + `rubrica-fidelidade-v1.txt` | Juiz LLM de fidelidade, validado contra rótulos humanos (só adotado com ≥ 85% de concordância) |
| `resultados/` | Rodadas versionadas (2.0.0 → 3.2.0) com `resultado.json`, `traces.jsonl` e comparações |
| `tests/test_controles.py` | Cada teste tenta uma ação indevida e verifica que foi bloqueada |
| `tests/test_conversa.py` | Extração de data/hora, recomendação, controle 5 e fluxo ponta a ponta no salão simulado |

### 6.6 Outras pastas

- **`logs/`** — saída real dos 10 cenários da demo, usada como evidência e verificada por `src/verificar.py`.
- **`docs/`** — documentação de projeto (veja a [seção 8](#8-documentação-complementar)).
- **`instructions/`** — enunciados das três entregas da disciplina e devolutiva.

---

## 7. Como executar

### 7.1 Pré-requisitos

- Python **3.11 ou superior**;
- Git;
- (opcional) chave da API do Gemini, para `MODO=gemini`;
- (opcional) backend do AgendeAki em execução, para `--backend agendeaki`.

### 7.2 Instalação

```bash
git clone <url-do-repositorio>
cd bot-agendeakiai
python -m venv .venv
```

Ative o ambiente virtual:

```bash
# Linux / macOS
source .venv/bin/activate
```

```powershell
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
```

Instale as dependências:

```bash
python -m pip install -r requirements.txt
# ou, de forma reprodutível com verificação de hash:
python -m pip install --require-hashes -r requirements.lock
```

> **Windows:** instale também `tzdata` (necessário para o fuso `America/Sao_Paulo`; ainda não consta no `requirements.txt`):
> ```powershell
> python -m pip install tzdata
> ```

### 7.3 Configuração

```bash
cp .env.example .env      # Windows: copy .env.example .env
```

| Variável | Uso |
|---|---|
| `MODO` | `mock` (padrão, sem LLM) ou `gemini` |
| `GEMINI_API_KEY`, `LLM_MODELO`, `LLM_CUSTO_USD_POR_MILHAO_ENTRADA/SAIDA` | Configuração do Gemini (só em `MODO=gemini`) |
| `API_BASE_URL`, `CLIENTE_EMAIL`, `CLIENTE_SENHA` | Backend real do AgendeAki |
| `LATITUDE`, `LONGITUDE`, `RAIO_KM`, `DATA_BUSCA` | Localização e data da busca no backend real |
| `AGENTE_SUSPENSO` | `1` suspende o agente (não consulta nem escreve nada) |
| `TRACES_ARQUIVO`, `VERSAO_SISTEMA` | Destino dos traces e rótulo de versão |

Para o uso local básico, deixe `MODO=mock` (ou vazio). Nunca faça commit do `.env`.

### 7.4 Demonstração rápida (100% local)

```bash
python -m src.demo                  # roda os 10 cenários e grava logs/
python -m src.verificar             # confere os logs
python conferir_grafo.py            # mostra nós e arestas do grafo
python -m src.verificar_checkpoint  # pausa e retoma em processos diferentes
```

### 7.5 Modo de um comando com aprovação humana

Terminal 1 — suba a API mock:

```bash
python -m src.mock_api
```

Terminal 2 — envie o pedido. O grafo consulta as opções e **pausa** antes de gravar:

```bash
python -m src.main --cliente-id cliente-001 --conversa-id conversa-123 \
  --message "Quero penteado clássico para casamento no Centro até R$ 150. Confirmo."
```

Retome a mesma conversa aprovando (ou use `rejeitar`, ou `--editar-opcao-id opc-005` para trocar por outra opção já consultada):

```bash
python -m src.main --cliente-id cliente-001 --conversa-id conversa-123 --retomar aprovar
```

Saída:

```json
{
  "resultado": "Agendamento agd-001 confirmado: Penteado clássico com Bianca no Studio Aurora, por R$ 120.00.",
  "fontes": ["API mock: catálogo de opções"],
  "suficiente": true
}
```

A aprovação expira em 15 minutos. Contrato completo em [docs/io.md](docs/io.md).

### 7.6 Modo conversa (chat)

```bash
# offline, com o salão simulado
python -m src.main --chat

# backend real (cria agendamentos na conta de CLIENTE_EMAIL quando você pedir)
python -m src.main --chat --backend agendeaki --api-base-url https://<url-da-api>
```

Exemplo:

```text
Você: Tenho uma reunião importante com clientes, preciso me arrumar.
AgendeAki: Salão mais próximo: ... Recomendo: ... Para qual dia você quer?
Você: amanhã
AgendeAki: Para quinta-feira, 12/11/2026, tenho estes horários de início: ...
Você: às 11h15, pode agendar
AgendeAki: Agendamento confirmado! ... Códigos: ...
```

### 7.7 Consulta ao backend real (somente leitura)

Preencha `API_BASE_URL`, `CLIENTE_EMAIL`, `CLIENTE_SENHA`, `LATITUDE` e `LONGITUDE` no `.env` (o que faltar é perguntado no terminal; a senha não aparece na tela):

```bash
python -m src.main --backend agendeaki --raio-km 5 --conversa-id consulta-real-01 \
  --message "Quero maquiagem natural em Moema até R$ 150."
```

Neste modo não há gravação de agendamento, memória nem checkpoint local. A data deve estar entre hoje e os próximos 60 dias.

### 7.8 Modo Gemini (opcional)

Preencha `GEMINI_API_KEY`, `LLM_MODELO` e as taxas no `.env` e defina `MODO=gemini`. O Gemini passa a redigir a resposta final e a recomendar serviços no chat; tudo é validado pelos controles 3/3b e, se falhar, o sistema volta às regras fixas. Há teto de US$ 0,01 e 4.000 tokens por chamada.

### 7.9 Testes e avaliação

Os testes e a suíte forçam `MODO=mock` e **não usam o `.env`**:

```bash
python -m pytest tests -q                                   # 80 testes
python -m evals.rodar --versao 3.2.0                        # suíte de 38 casos
python -m evals.rodar --versao 3.2.0-sem-controles --sem-controles   # linha de base
python -m evals.comparar evals/resultados/<rodada-A> evals/resultados/<rodada-B>
python -m evals.metricas
```

Avaliações que usam Gemini (geram custo): `python -m evals.rodar --modo gemini --casos <ids>`, `python -m src.avaliar_prompt` e `python -m evals.juiz preparar | julgar | validar`.

### 7.10 Operação

- **Suspender o agente:** `AGENTE_SUSPENSO=1` no ambiente.
- **Traces:** `logs/traces.jsonl` (um span por linha; filtre por `trace_id`). Veja [docs/observabilidade.md](docs/observabilidade.md).
- **Apagar os dados de um cliente:**

  ```bash
  python -m src.esquecer --cliente-id cliente-001 --confirmar
  ```

---

## 8. Documentação complementar

| Documento | Conteúdo |
|---|---|
| [docs/case.md](docs/case.md) | Problema, usuários, regras e casos difíceis |
| [docs/arquitetura.md](docs/arquitetura.md) | Desenho completo do grafo e do modo conversa |
| [docs/grafo.md](docs/grafo.md) | Padrões, estado e reducers |
| [docs/humano.md](docs/humano.md) | Human-in-the-loop |
| [docs/io.md](docs/io.md) | Contrato de entrada e saída |
| [docs/rag.md](docs/rag.md) | Recuperação de regras |
| [docs/memoria.md](docs/memoria.md) | Memória e conversa |
| [docs/prompts.md](docs/prompts.md) | Plano de prompt engineering |
| [docs/modelos.md](docs/modelos.md) / [docs/model-card.md](docs/model-card.md) | Escolha do modelo e model card |
| [docs/seguranca.md](docs/seguranca.md) | Ameaças, controles e testes |
| [docs/evals.md](docs/evals.md) | Metodologia e resultados da avaliação |
| [docs/observabilidade.md](docs/observabilidade.md) | Traces, métricas e SLO |
| [docs/medicao-baseline.md](docs/medicao-baseline.md) | Protocolo de medição da linha de base |
| [docs/mudancas.md](docs/mudancas.md) | Histórico de versões |
| [docs/fontes.md](docs/fontes.md) | Referências consultadas |

---

## 9. Grupo

- Emily Oliveira
- Felipe Macena
- Matheus Rodrigues
