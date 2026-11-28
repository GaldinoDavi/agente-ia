<div align="center">

# 🤖 Estudos de Agentes e RAG

**Aprendendo RAG e agentes de IA escrevendo o próprio código, com SDK cru e sem framework.**

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![uv](https://img.shields.io/badge/gerenciado_com-uv-DE5FE9?logo=uv&logoColor=white)
![Status](https://img.shields.io/badge/status-começando-yellow)

</div>

---

Este é um repositório de estudo baseado na **Jornada de Dados**.

## 🎯 Objetivo

Entender RAG e agentes de IA implementando cada peça à mão, para saber o que os frameworks fazem por baixo.

## 🧭 Como estudo aqui

Cada ideia é escrita direto no SDK do provedor. Quando há um equivalente em framework, comparo os dois:

> **No framework é assim** → **por baixo acontece isto** → **no SDK cru fica assim**

O coração disso é o loop do agente:

```mermaid
flowchart LR
    A([Pergunta]) --> B[Chama o modelo]
    B --> C{Pediu alguma<br/>ferramenta?}
    C -- não --> D([Resposta final])
    C -- sim --> E[Executa as ferramentas]
    E --> F[Devolve os pedidos<br/>e os resultados]
    F --> G{Atingiu o teto<br/>de iterações?}
    G -- não --> B
    G -- sim --> H([Interrompe])
```

## 🗺️ Trilha

Legenda: ⬜ a fazer · 🟨 em andamento · ✅ concluído

### RAG

| Assunto | Pasta neste repositório | Status |
|---|---|:---:|
| Fundamentos de RAG | `01-rag-basico/` | ⬜ |
| Embeddings | `02-embeddings-e-busca/` | ⬜ |
| Bancos vetoriais | `02-embeddings-e-busca/` | ⬜ |
| Retrievers | `02-embeddings-e-busca/` | ⬜ |
| Agente com RAG | `03-rag-como-ferramenta/` | ⬜ |
| Avaliação | a definir | ⬜ |

### Agentes

| Assunto | Pasta neste repositório | Status |
|---|---|:---:|
| Fundamentos de agentes | `04-agente-loop/` | ⬜ |
| Ferramentas e MCP | a definir | ⬜ |
| Sistemas de memória | a definir | ⬜ |
| Múltiplos agentes | a definir | ⬜ |
| Humano no loop | a definir | ⬜ |

As pastas são criadas conforme o estudo avança. Cada uma terá um `README.md` curto com o que estuda e o que foi aprendido.

## 📏 Regras do código

| Regra | Por quê |
|---|---|
| 🔁 Todo loop de agente tem **teto de iterações** | Evita loop infinito e gasto sem controle |
| 🛑 O loop para quando **não há tool calls** | É mais confiável que procurar palavra-chave |
| ↔️ As **duas mensagens do vaivém** voltam ao modelo | O pedido do assistente e uma resposta para cada `tool_call_id` |
| 📊 O consumo é registrado pelo campo `usage` | Permite acompanhar o custo |
| ⚙️ O modelo fica numa **constante única** (`MODELO`) | Troca de modelo em um só lugar |
| 🧪 Ferramentas **simuladas** com dicionários | Nada escreve em sistemas reais |
| 🔑 Chave da API **só no `.env`** | Nunca no código nem nos commits |

## 🚀 Como rodar

Pré-requisito: [uv](https://docs.astral.sh/uv/) instalado.

```bash
uv sync                  # cria o ambiente e instala o projeto
uv run estudos-agentes   # testa a instalação
```

## 📁 Estrutura

```text
estudos-agentes/
├── src/estudos_agentes/   # pacote Python
├── CLAUDE.md              # instruções para o assistente de código
├── pyproject.toml         # dependências e metadados
└── README.md
```

---

<div align="center">

Feito por **David**, um estudo de cada vez. 📚

</div>
