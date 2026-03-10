# Pipeline de Dados do Bot Dot

Este projeto faz parte do meu aprendizado na **EBAC** e demonstra a construção de um pipeline de dados com objetivo de capturar mensagens de um grupo de teste no Telegram e transformá-las em dados estruturados prontos para análise SQL.

## Contexto

No cenário atual, chatbots não são apenas interfaces de conversação; eles são fontes valiosas de dados. Porém, esses dados precisam ser processados para melhor uso e entendimento.

    Dados Transacionais (OLTP): É o dado em movimento. São dados otimizados para escrita e leitura individual, geralmente em formato JSON.

    Dados Analíticos (OLAP): É o dado organizado para análise. 

  ## Sistema Transacional
  
  O Telegram é uma plataforma de mensagens amplamente utilizada devido à sua API aberta. Através do BotFather, criei o Dot Bot. Para a ingestão, utilizei um Webhook. 

  ## Sistema Analítico

O fluxo de dados divide-se em três camadas principais:

1.  **Ingestão:** As mensagens enviadas ao grupo do Telegram chegam via Webhook. Uma API Gateway recebe os dados e aciona uma função AWS Lambda. O dado bruto (JSON) é salvo no Amazon S3 (Camada Raw).

   <img width="1523" height="411" alt="image" src="https://github.com/user-attachments/assets/096b2583-a0ca-40f6-9e18-dddbfcc9eeb5" />
   <img width="1258" height="562" alt="image" src="https://github.com/user-attachments/assets/8a5bb8f7-d3cb-466f-b453-f2f218be6a5f" />

2.  **ETL (Extract, Transform, Load):**  Uma segunda função Lambda é agendada via EventBridge para rodar diariamente. Os dados foram limpos, filtrados (focando em mensagens de texto) e convertidos para o formato Parquet usando a biblioteca `PyArrow`. O resultado é salvo em uma partição por data no S3 (Camada Enriched).

   <img width="1526" height="427" alt="image" src="https://github.com/user-attachments/assets/cec241a9-1f7b-474a-ad87-c617892becc8" />
   <img width="1253" height="456" alt="image" src="https://github.com/user-attachments/assets/41534743-5105-4707-aa12-e4b04bcc6678" />
   <img width="1526" height="653" alt="image" src="https://github.com/user-attachments/assets/f1a9e7fc-d8c9-4abe-9642-e690c2371180" />

4.  **Apresentação (Analytics):** Utilizei o Amazon Athena para criar uma tabela particionada sobre os arquivos Parquet. Com isso, é possível realizar consultas SQL complexas para extrair insights do grupo.

   <img width="1510" height="527" alt="image" src="https://github.com/user-attachments/assets/15fdaf81-2b17-4097-9ecf-e9dfb444c01f" />
   <img width="810" height="440" alt="image" src="https://github.com/user-attachments/assets/64ab627f-d203-4ec0-87bb-c8a53986dc7e" />


## Resultados e Insights

Através do AWS Athena, é possível extrair métricas de engajamento dos usuários. Abaixo, um exemplo de consulta que calcula a média de comprimento das mensagens por usuário:

![Resultado de Consulta no Athena](<img width="1154" height="415" alt="image" src="https://github.com/user-attachments/assets/06a9e0b1-cf6f-4aa6-9433-7b2c536cb97b" />
) 

## Tecnologias Utilizadas

* **Linguagem:** Python 3.10 (`boto3`, `pyarrow`, `pandas`)
* **Infraestrutura Cloud:** AWS (S3, Lambda, API Gateway, Athena, EventBridge)
* **Fonte de Dados:** Telegram Bot API
* **Formato de Armazenamento:** JSON (Raw) e Parquet (Enriched)


Desenvolvido por **Manoela Santos** como projeto prático de Analista de Dados
