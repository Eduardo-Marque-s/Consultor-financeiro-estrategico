# Consultor-financeiro-estrategico
Workflow no n8n com agentes de IA para análise de DRE, Fluxo de Caixa e Orçamento
# 📊 CFO Estratégico IA - Workflow automatizado no n8n

Este projeto é um assistente financeiro automatizado construído no n8n. Ele atua como um CFO Estratégico, orquestrando agentes de Inteligência Artificial para analisar dados financeiros de planilhas e gerar relatórios executivos rápidos e acionáveis para tomadores de decisão.

## 🧠 Como Funciona
O sistema extrai informações de 4 pilares gerenciais via Google Sheets e utiliza um Agente Principal (CFO) integrado à IA para delegar tarefas a 4 especialistas autônomos:

*   **Fluxo de Caixa:** Analisa liquidez, classifica entradas/saídas e calcula o saldo operacional livre do período.
*   **DRE (Regime de Competência):** Apura a Receita Líquida, Margem Bruta e Resultado Operacional, avaliando a eficiência tributária.
*   **Orçamento (FP&A):** Compara valores orçados vs. realizados, calcula desvios (variância) e aponta anomalias estratégicas.
*   **Controle e Governança:** Audita processos em busca de quebras de compliance, vazamentos operacionais de caixa e riscos de passivo fiscal.

O resultado é consolidado pelo agente orquestrador e enviado automaticamente por e-mail em formato de *briefing* gerencial de leitura rápida.

## 🗺️ Estrutura do Workflow
Abaixo, o desenho lógico do fluxo das informações, desde os gatilhos até os *Tools* dos agentes e o disparo final:

![Estrutura do Workflow](Consultor%20financeiro%20estrategico.jpg)

## 🚀 Tecnologias e Ferramentas Utilizadas
*   **n8n:** Orquestração do workflow e utilização de nós do LangChain (Agent e Tools).
*   **Google Gemini (3.5 Flash):** LLM (Large Language Model) responsável pelo raciocínio lógico, cálculos matemáticos e análise de dados.
*   **Google Sheets:** Fonte de extração dos dados brutos.
*   **Gmail:** Disparo do relatório executivo estruturado.
