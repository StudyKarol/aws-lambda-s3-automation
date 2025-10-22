#  Arquitetura Serverless para Processamento Automatizado de Arquivos

<img width="1016" height="649" alt="image" src="https://github.com/user-attachments/assets/a26388fb-a097-457c-8a1a-82b3121fc7ec" />


## TEMA: Automação com S3 e Lambda

Aprendi a criar um fluxo de trabalho Serverless completo na AWS! Esse diagrama mostra como um arquivo que eu subo vira um dado consultável em um banco de dados. É a base para qualquer projeto de processamento de dados na nuvem.

---

### 1. A Entrada de Dados 

| Etapa | Componente AWS | Aprendizado |
| :--- | :--- | :--- |
| **Gera e Posta** | `USER` | Sou eu ou meu código subindo um arquivo (ex: uma Nota Fiscal, uma imagem, um CSV). |
| **Armazenamento** | `S3 (Amazon Simple Storage Service)` | É o "balde" que guarda o **Arquivo**. É muito confiável. O arquivo é **"Postado"** aqui. |
| **Acionamento** | `TRIGGER` | A parte mágica! Eu configuro o S3 para, **automaticamente**, avisar o Lambda que um arquivo novo chegou. |
| **Tópico:** Entendendo o Amazon S3 | - | O S3 é perfeito para receber *uploads* e disparar ações. |

### 2. O Processamento Automático (A "Mão na Massa" do Servidor)

| Etapa | Componente AWS | Aprendizado |
| :--- | :--- | :--- |
| **Processamento** | `LAMBDA (1)` | É o código que roda **sem eu ligar um servidor**. Ele é ativado pelo S3, lê o arquivo, processa e prepara os dados. |
| **Persistência** | `DYNAMO DB` | É o meu banco de dados NoSQL. A função Lambda faz o **"Grava no BD"** aqui. Ele é rápido e serverless também! |
| **Tópico:** Tarefas automatizadas com S3 e Lambda | - | O Lambda faz o trabalho pesado de processar o arquivo (ex: extrair o nome do cliente, o valor, etc.) e registrar o resultado. |

### 3. A Consulta de Dados (Como o Cliente Acessa)

| Etapa | Componente AWS | O que eu entendi (Aprendizado) |
| :--- | :--- | :--- |
| **Interface Pública** | `API GATEWAY` | É a porta de entrada da minha aplicação. Ele cria uma URL segura para o **Cliente** fazer a **"CONSULTA NF"**. |
| **Lógica da Consulta** | `LAMBDA (2)` | O API Gateway chama este segundo Lambda para **"Executar"** a busca no DynamoDB. Ele só busca, não processa o arquivo. |
| **Cliente** | `Cliente` | Quem usa a API (pode ser um app, um site, ou outro serviço) para ver o dado que eu processei. |
| **Tópico:** Estudo de Caso / Upload de Arquivos com Processamento e Registro no DynamoDB | - | O fluxo termina com a exposição segura dos dados processados, mostrando que o ciclo de vida do arquivo está completo. |

---

### 🛠️ Configuração Local (Para o Próximo Passo!)

O desafio é configurar tudo isso localmente.

* **Ferramenta Principal:** **LocalStack**.
