# Copiloto Inteligente para Decisão Comercial no Ramo Financeiro

## Sobre o projeto

Este repositório implementa um copiloto inteligente de apoio à decisão comercial aplicado ao domínio financeiro, desenvolvido como projeto final do curso de extensão em Fundamentos e Operação Prática em IA do SENAI Cimatec, conduzido pelo professor Eduardo Moraes.

A arquitetura envolve múltiplos modelos de Machine Learning especializados, orquestrados por uma LLM, expostos através de uma interface interativa.

## Como utilizar

1. Rode o comando `cp .env.example .env` para criar o arquivo de variáveis do ambiente.
2. Preencha a variável `OPENAI_API_KEY` com a sua chave API da OpenAI.
3. Rode o comando `uv sync` para criar o ambiente virtual e sincronizar as dependências do projeto.
4. Rode todas as células do notebook `copiloto_consulta_mkt_financeiro_ia.ipynb`.
5. Navegue até a célula `Playground interativo` e siga as instruções de uso.

## Dataset

**Bank Marketing Dataset** — UCI Machine Learning Repository (Moro et al., 2011)

Os dados são provenientes de campanhas de marketing direto por telefone de uma instituição bancária portuguesa, realizadas entre maio de 2008 e novembro de 2010. Cada registro representa um contato com um cliente e o desfecho da campanha: se o cliente aderiu ou não a um depósito a prazo bancário.

- **41.188 registros** | **20 variáveis de entrada** | **1 variável alvo** (`y`)
- Variáveis de perfil do cliente: idade, profissão, estado civil, escolaridade, situação de crédito
- Variáveis de campanha: número de contatos, resultado de campanhas anteriores, intervalo desde o último contato
- Variáveis macroeconômicas: taxa de variação do emprego, índice de confiança do consumidor, Euribor 3 meses

## Arquitetura do sistema

O sistema é composto por cinco módulos:

**1. Módulo de Classificação**
Modelo de Regressão Logística treinado para estimar a probabilidade de um cliente aderir ao produto financeiro. Responde perguntas como: *"Este cliente tem alta propensão de adesão?"*.

**2. Módulo de Previsão**
Série temporal mensal reconstruída a partir da ordenação cronológica do dataset. Um modelo de Regressão Linear com features de tendência, lags e sazonalidade estima o volume de adesões esperado para o próximo período. Responde perguntas como: *"A demanda por adesão deve subir no próximo mês?"*

**3. Módulo de Recomendação**
Clusterização KMeans sobre os clientes que aderiram ao produto identifica quatro perfis de sucesso. Para um novo cliente, calcula-se a similaridade por cosseno entre seu vetor de features e os centroides dos clusters, retornando as ações comerciais mais adequadas ao seu perfil. Responde perguntas como: *"Qual abordagem comercial devo usar com este cliente?"*

**4. Agente Orquestrador**
Camada de decisão que interpreta a pergunta do usuário, roteia para o módulo correto e devolve uma resposta consultiva em linguagem de negócio — não apenas o número do modelo. Suporta roteamento via LLM, provida pela OpenAI, com fallback heurístico por palavras-chave. Indica confiança do modelo e necessidade de revisão humana quando pertinente.

**5. Interface Interativa**
Playground construído com `ipywidgets` que permite submeter perguntas livres, selecionar um cliente, escolher o provedor LLM e visualizar a resposta completa do agente com todos os metadados.
