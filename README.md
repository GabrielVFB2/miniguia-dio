# 🧠 Miniguia de Estudos com NotebookLM: Fundamentos de RAG (Retrieval-Augmented Generation)

Este repositório documenta o meu processo de aprendizagem ativa na criação de um Caderno Temático no NotebookLM, focado em curadoria de conhecimento, pensamento crítico e Engenharia de Prompts, desenvolvido para o desafio de projeto da **DIO (Digital Innovation One)**.

---

## 🎯 Contexto e Objetivos

O tema escolhido para este caderno foi **RAG (Geração Aumentada por Recuperação)**. Escolhi este assunto porque compreender como as IAs consultam bases de dados externas para reduzir alucinações é uma habilidade fundamental no mercado de tecnologia atual.

**Meus principais objetivos de estudo foram:**
* Entender a arquitetura básica de um sistema RAG.
* Compreender o papel dos *Embeddings* e Bancos de Dados Vetoriais.
* Consolidar o conhecimento de forma clara para consultas futuras.
* Praticar a extração de informações complexas usando o NotebookLM.

---

## 📚 Curadoria de Fontes

Para alimentar o NotebookLM com informações precisas e de alta qualidade, selecionei as seguintes fontes abertas:

1. **[O que é RAG? - IBM](https://www.ibm.com/br-pt/topics/retrieval-augmented-generation):** Artigo conceitual que explica os fundamentos da tecnologia e seus benefícios corporativos.
2. **[O que é a Geração Aumentada de Recuperação? - AWS](https://aws.amazon.com/pt/what-is/retrieval-augmented-generation/):** Documentação técnica que detalha a arquitetura e o fluxo de dados.
3. **[Conceitos Básicos de LLMs e RAG - LangChain Docs](https://python.langchain.com/docs/get_started/introduction):** Documentação (em PDF gerado a partir do site) com foco na implementação prática de agentes e recuperação de contexto.

---

## 🛠️ Engenharia de Prompts e "Cicatrizes"

Abaixo, documento a evolução da minha comunicação com a IA, mostrando como refinei as perguntas para obter os melhores resultados (Troubleshooting).

| Tentativa | Prompt Utilizado | Resultado Obtido | Cicatriz / Aprendizado |
| :--- | :--- | :--- | :--- |
| **1 (Ingênuo)** | *"O que é RAG?"* | Resposta muito genérica e teórica, sem detalhes de como funciona na prática. | Perguntas amplas geram respostas rasas. Faltou pedir o passo a passo da arquitetura. |
| **2 (Intermediário)** | *"Com base nos documentos da AWS, explique como funciona o RAG usando a analogia de uma biblioteca."* | A explicação ficou excelente e didática, mas gerou um bloco de texto gigante, difícil de ler. | A IA precisa de comandos de formatação. Faltou pedir para organizar em tópicos curtos. |
| **3 (Avançado/Sucesso)** | *"Atue como um Engenheiro de IA. Sintetize as 3 fontes em uma explicação de 3 etapas (Ingestão, Recuperação, Geração) sobre o funcionamento do RAG. Use bullet points e negrito nos termos técnicos."* | A resposta veio perfeitamente estruturada, cruzando as informações da IBM e AWS com clareza técnica e fácil leitura. | Definir uma "persona", limitar o escopo (3 etapas) e ditar a formatação (bullet points) é o segredo. |

---

## 📖 Miniguia de Estudo (Entrega Final)

### 1. Resumo Estruturado: Como o RAG funciona
O fluxo de um sistema RAG pode ser resumido em três etapas principais:
* **Ingestão (Preparação dos Dados):** Documentos externos (PDFs, sites) são fatiados em pequenos pedaços (*chunks*), transformados em números (*embeddings*) e salvos em um banco de dados vetorial.
* **Recuperação (Retrieval):** Quando o usuário faz uma pergunta, o sistema busca no banco de dados vetorial os fragmentos de texto mais relevantes e parecidos com o contexto da pergunta.
* **Geração (Augmented Generation):** O sistema envia a pergunta original do usuário + os fragmentos de texto recuperados para o Modelo de Linguagem (LLM), que lê tudo e formula uma resposta precisa, baseada nos fatos encontrados.

### 2. Glossário
* **LLM (Large Language Model):** Modelo de inteligência artificial treinado em vastas quantidades de texto para entender e gerar linguagem humana (ex: Gemini, GPT).
* **Embeddings:** A tradução de palavras ou frases para listas de números (vetores), permitindo que a IA entenda o significado e a proximidade semântica entre os textos.
* **Banco de Dados Vetorial:** Um tipo especial de banco de dados otimizado para armazenar e buscar *embeddings* rapidamente.
* **Alucinação:** Quando a IA gera respostas falsas ou inventadas com excessiva confiança. O RAG ajuda a mitigar isso.

### 3. Prompts Reutilizáveis para Revisão
Para testar meus conhecimentos no futuro usando este mesmo caderno no NotebookLM, guardei os seguintes prompts de aprendizagem:

> 💡 *"Gere um quiz de 5 perguntas de múltipla escolha sobre Bancos de Dados Vetoriais com base no material fornecido. Só me mostre as respostas depois que eu tentar responder."*

> 💡 *"Crie 3 flashcards resumindo a diferença entre Ingestão, Recuperação e Geração. Formate como: Frente do Cartão | Verso do Cartão."*

> 💡 *"Explique o conceito de Embeddings como se eu tivesse 10 anos de idade, utilizando um exemplo com brinquedos."*

---
*Projeto criado por [Gabriel Victor / gabrielvfb2] para fins de estudo.*
