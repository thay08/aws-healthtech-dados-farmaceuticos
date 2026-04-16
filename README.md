# 📊 Projeto AWS – Arquitetura HealthTech para Dados Farmacêuticos

Este repositório apresenta um projeto prático de implementação de serviços AWS com foco em redução de custos, escalabilidade e análise de dados farmacêuticos, desenvolvido como parte de um desafio educacional da DIO.

## Contexto do Projeto

A empresa fictícia Abstergo HealthTech Solutions atua no setor de HealthTech, trabalhando com grandes volumes de dados provenientes de:

- Pesquisas clínicas  
- Exames laboratoriais  
- Informações farmacológicas  
- Análises para apoio à decisão médica  

O desafio consistiu em selecionar serviços AWS estratégicos que proporcionassem redução imediata de custos operacionais, mantendo segurança, desempenho e boas práticas de governança de dados.


## Objetivos

- Reduzir custos com infraestrutura computacional
- Centralizar dados farmacêuticos em um Data Lake
- Eliminar servidores dedicados para análise de dados
- Garantir escalabilidade, disponibilidade e controle financeiro
- Aplicar conceitos de Cloud Computing e Data Engineering


## Serviços AWS Utilizados

### 🔹 Amazon EC2 + Elastic Load Balancer
- Infraestrutura computacional sob demanda
- Balanceamento de carga entre aplicações HealthTech
- Redução de custos com servidores ociosos

### 🔹 Amazon S3
- Armazenamento escalável de dados farmacêuticos
- Implementação de Data Lake
- Uso de políticas de ciclo de vida para otimização de custos

### 🔹 AWS Glue
- Catalogação e preparação de dados
- ETL serverless
- Integração com o Data Lake no S3

### 🔹 Amazon Athena
- Consultas SQL diretamente no S3
- Análise de dados sem necessidade de servidores
- Pagamento apenas por dados processados

## Arquitetura da Solução

A arquitetura adotada segue um modelo serverless e escalável, ideal para ambientes de HealthTech e análise de dados farmacêuticos:

- Aplicações executando em EC2
- Balanceamento via Elastic Load Balancer
- Dados armazenados no Amazon S3
- Processamento e catálogo com AWS Glue
- Consultas analíticas com Amazon Athena

> O diagrama completo da arquitetura está disponível na pasta `/arquitetura`.

## 📁 Estrutura do Repositório

📦 Modelo Relatorio
 ├── modelo-relatorio.md
 └── 📁 Imagem
     └── diagrama-arquitetura-aws.png