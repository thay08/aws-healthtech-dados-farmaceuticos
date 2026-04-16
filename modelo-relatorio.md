# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 14/04/2026  
Empresa: Abstergo HealthTech Solutions  
Responsável: Thaynara Damasceno Machado  

## Introdução

Este relatório apresenta o processo de implementação de serviços AWS na empresa Abstergo HealthTech Solutions, realizado por Thaynara Damasceno Machado.  
A organização atua no setor de HealthTech, com foco no processamento, armazenamento e análise de dados farmacêuticos, incluindo informações de pesquisa clínica, dados laboratoriais e sistemas de apoio à decisão médica.O objetivo do projeto foi selecionar 3 serviços da Amazon Web Services (AWS) que possibilitassem redução imediata de custos, mantendo alta disponibilidade, segurança da informação e conformidade com normas do setor da saúde, como LGPD e boas práticas de governança de dados.

## Descrição do Projeto

O projeto foi estruturado em três etapas, cada uma direcionada à otimização de custos e à modernização da infraestrutura tecnológica utilizada no gerenciamento e análise de dados farmacêuticos.

### Etapa 1 – Amazon EC2 + Elastic Load Balancer

- Nome da ferramenta: Amazon EC2 (Elastic Compute Cloud) + Elastic Load Balancer  
- Foco da ferramenta: Otimização de recursos computacionais  
- Descrição do caso de uso:  A empresa mantinha servidores dedicados para aplicações de análise de dados clínicos e farmacológicos, os quais ficavam subutilizados fora dos períodos de processamento intensivo. Com a migração para instâncias EC2 sob demanda, juntamente com o Elastic Load Balancer, foi possível distribuir a carga de processamento de forma inteligente, garantindo escalabilidade automática conforme a necessidade real dos sistemas de HealthTech.

Benefício principal: redução de custos com servidores físicos e eliminação de investimentos antecipados em infraestrutura ociosa.

### Etapa 2 – Amazon S3 para Data Lake Farmacêutico

-Nome da ferramenta: Amazon S3 (Simple Storage Service)  
-Foco da ferramenta: Armazenamento escalável e econômico de dados farmacêuticos  
-Descrição do caso de uso:  A Abstergo HealthTech centraliza grandes volumes de dados provenientes de exames laboratoriais, estudos clínicos e histórico de medicamentos.  
O Amazon S3 foi adotado como um Data Lake, permitindo o armazenamento seguro, durável e altamente escalável desses dados.
A aplicação de camadas de armazenamento e políticas de ciclo de vida possibilitou mover automaticamente dados antigos ou pouco acessados para classes de menor custo.

Benefício principal: diminuição significativa dos gastos com armazenamento, mantendo integridade, rastreabilidade e conformidade regulatória.

### Etapa 3 – AWS Glue + AWS Athena

- Nome da ferramenta: AWS Glue e AWS Athena  
- Foco da ferramenta: Análise de dados sem necessidade de servidores dedicados  
- Descrição do caso de uso:  Para análise de grandes volumes de dados farmacêuticos, anteriormente eram utilizados servidores de banco de dados sempre ativos.  
Com a adoção do AWS Glue para catalogação e preparação dos dados e do AWS Athena para consultas sob demanda diretamente no S3, eliminou-se a necessidade de infraestrutura dedicada para análise.

Benefício principal: pagamento apenas pelo volume de dados consultado, reduzindo custos e acelerando análises clínicas e farmacológicas.

## Conclusão

A implementação dos serviços AWS na Abstergo HealthTech Solutions possibilitou uma redução imediata de custos operacionais, além de maior eficiência na gestão e análise de dados farmacêuticos.
A abordagem baseada em serviços escaláveis, sob demanda e orientados a dados fortalece a capacidade da empresa em inovar no setor de HealthTech, garantindo segurança, desempenho e sustentabilidade financeira.
Recomenda-se a continuidade do uso das soluções implementadas e a avaliação constante de novos serviços de análise avançada e inteligência artificial aplicados à saúde.

## Anexos

- Diagramas de arquitetura HealthTech na AWS  
- Estrutura do Data Lake farmacêutico  
- Relatórios de custos estimados (AWS Cost Explorer)  
- Documentação de segurança e governança de dados  


**Thaynara Damasceno Machado**