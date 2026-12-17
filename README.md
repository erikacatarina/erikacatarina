<p align="right">
  🇧🇷 Português | <a href="https://github.com/erikacatarina/erikacatarina/blob/main/README.en.md">🇺🇸 English</a>
</p>

<h1 align="center">Oi, eu sou a Érika 👋⚖️</h1>

<p align="center">
  Cientista de Dados Júnior | IA Generativa • RAG • Machine Learning • Python • Databricks
</p>

---

### Sobre mim

Sou cientista de dados júnior com formação em Direito. Meu foco é **ciência de dados, IA generativa e engenharia de IA**: preparar os dados, treinar ou conectar o modelo e entregar algo que as pessoas consigam usar.

Concluí o **Programa Lighthouse da Indicium AI**, onde atuei em ingestão de dados, modelagem com dbt, previsão de demanda e um assistente com RAG.

A formação jurídica pesa na forma como construo IA: penso em LGPD e sigilo desde o desenho do sistema, quero respostas que citem a fonte e registro o motivo de cada decisão técnica.

---

### Tecnologias

**IA Generativa e Engenharia de IA**

![Databricks](https://img.shields.io/badge/Databricks_AI_Search-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![spaCy](https://img.shields.io/badge/spaCy-09A3D5?style=for-the-badge&logo=spacy&logoColor=white)

**Ciência de Dados e Machine Learning**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)
![CatBoost](https://img.shields.io/badge/CatBoost-5C4B00?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

**Engenharia de Dados e Software**

![SQL](https://img.shields.io/badge/SQL-00758F?style=for-the-badge)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

---

### Projetos em destaque

#### ⚖️ [Assistente Jurídico com RAG](https://github.com/erikacatarina/chatbot_adv)

Assistente de pesquisa interna para um escritório de advocacia fictício. O objetivo é responder perguntas sobre os documentos do escritório citando sempre o documento e o trecho de origem. **Em desenvolvimento.**

O que já está pronto:

- Leitura de PDF, DOCX e TXT, com OCR para documentos escaneados
- Detecção de dados pessoais com conferência de dígito verificador (CPF, CNPJ e número de processo)
- Pseudonimização reversível, para proteger os dados antes de enviar texto a um LLM externo
- Experimento com 8 configurações para detectar nomes de pessoas: a melhor com spaCy encontrou 26 de 26 nomes, com 87% de precisão, em 30 documentos fictícios
- Banco PostgreSQL + pgvector modelado com permissões por cliente, processo e nível de sigilo
- Decisões de arquitetura documentadas (ADRs) e testes automatizados

Próximas etapas: indexação, busca híbrida, geração de respostas e API.

**Tech:** Python • PostgreSQL • pgvector • spaCy • Hugging Face • Docker • Pytest

#### ⚓ [LH Nautical: Dados, Previsão de Demanda e Assistente de IA](https://github.com/erikacatarina/LH_Project_Indicium-AI-)

Projeto em equipe do Programa Lighthouse. Cobre a jornada do dado de um varejo náutico, da extração no SQL Server até um assistente que responde perguntas em linguagem natural.

Minha contribuição:

- Ingestão de 13 tabelas para a camada Bronze com PySpark
- Configuração dos ambientes de desenvolvimento e produção com Databricks Asset Bundles
- Modelos dbt nas camadas staging, intermediate e marts, incluindo a tabela fato de devoluções
- Análise exploratória para a previsão de demanda e escolha da frequência mensal
- Análise da necessidade de novos centros de distribuição
- Embeddings e indexação vetorial do assistente com RAG
- Relatório mensal automatizado com os resultados da previsão

Resultado da equipe: o modelo CatBoost superou a média móvel entre 11% e 21%, conforme a época do ano.

**Tech:** Databricks • PySpark • dbt • MLflow • CatBoost • RAG • Power BI

#### 📈 [Painel de Ações da B3](https://github.com/erikacatarina/consulta_streamlit)

Painel interativo para acompanhar e comparar ações da bolsa brasileira.

- Comparação de rentabilidade em base 100, com filtro de ações e período
- Cálculo de variação, mínimo, máximo e volatilidade anualizada
- Exportação das cotações para Excel
- Testes automatizados com dados simulados, sem depender da internet

**Tech:** Python • Streamlit • Pandas • yfinance • Pytest

---

### Certificações

- ✅ Databricks Certified Generative AI Engineer Associate
- ✅ Databricks Certified Machine Learning Associate

---

### Vamos conversar

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/erikasantacatarina)
