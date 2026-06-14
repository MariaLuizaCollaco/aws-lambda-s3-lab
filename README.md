# Tarefas Automatizadas com Amazon S3 e AWS Lambda

## Descrição

Este desafio teve como objetivo consolidar conhecimentos sobre automação de tarefas utilizando AWS Lambda e Amazon S3, explorando a integração entre serviços da AWS e conceitos de computação serverless.

## Objetivos de Aprendizagem

- Compreender o funcionamento do Amazon S3;
- Entender o conceito de computação serverless com AWS Lambda;
- Conhecer a integração entre S3 e Lambda através de eventos;
- Explorar o uso do DynamoDB para armazenamento de dados;
- Utilizar o LocalStack para simulação de serviços AWS em ambiente local.


## Fluxo da Solução

1. Um arquivo é enviado para um bucket S3;
2. O evento de upload aciona automaticamente uma função Lambda;
3. A função processa as informações do arquivo;
4. Os dados processados são registrados no DynamoDB;
5. As informações ficam disponíveis para consulta e monitoramento.

## Exemplo de Caso de Uso

Uma empresa pode utilizar essa arquitetura para processar documentos enviados por usuários. Sempre que um arquivo for enviado ao S3, uma função Lambda poderá validar o conteúdo e registrar informações relevantes em uma tabela DynamoDB de forma automática.

## Benefícios da Arquitetura

- Automação de processos;
- Redução de tarefas manuais;
- Escalabilidade automática;
- Menor necessidade de gerenciamento de infraestrutura;
- Integração entre diferentes serviços da AWS.

## Insights Adquiridos

- Entendi como eventos podem automatizar fluxos de trabalho na AWS;
- Aprendi o funcionamento básico do AWS Lambda;
- Compreendi a integração entre Amazon S3 e Lambda;
- Conheci o papel do DynamoDB no armazenamento de dados processados;
- Aprendi como o LocalStack pode auxiliar no desenvolvimento e testes locais;
- Percebi como arquiteturas serverless simplificam a implementação de soluções escaláveis.

## Conclusão

Este laboratório permitiu compreender na prática como serviços da AWS podem trabalhar em conjunto para automatizar tarefas, utilizando eventos, processamento serverless e armazenamento de dados de forma eficiente e escalável.
