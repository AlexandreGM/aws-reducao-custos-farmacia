# Seleção e Justificativa dos Serviços AWS

## Projeto: Redução de Custos em Farmácias

**Empresa:** FarmaVida Distribuidora e Farmácia LTDA

## 1. Objetivo da Arquitetura

A arquitetura proposta tem como objetivo modernizar a infraestrutura tecnológica da FarmaVida Distribuidora e Farmácia LTDA por meio da utilização de três serviços da Amazon Web Services (AWS).

A seleção considera as necessidades de processamento, armazenamento e gerenciamento de informações da empresa, buscando reduzir custos operacionais, melhorar a organização dos dados e permitir maior flexibilidade na utilização dos recursos tecnológicos.

## 2. Serviços AWS Selecionados

### Etapa 1 — Amazon EC2

**Serviço:** Amazon Elastic Compute Cloud (EC2).

**Foco:** Computação em nuvem.

**Descrição:** O Amazon EC2 oferece capacidade computacional por meio de servidores virtuais, permitindo executar aplicações e sistemas sem a necessidade de manter toda a infraestrutura física localmente.

**Aplicação na empresa:** Hospedar o sistema de gerenciamento da farmácia, responsável pelas operações de consulta e controle de estoque, vendas e demais atividades administrativas.

**Benefícios esperados:**
- Redução da dependência de servidores físicos próprios.
- Dimensionamento dos recursos conforme a demanda.
- Flexibilidade na contratação e utilização da capacidade computacional.

### Etapa 2 — Amazon S3

**Serviço:** Amazon Simple Storage Service (S3).

**Foco:** Armazenamento de objetos em nuvem.

**Descrição:** O Amazon S3 permite armazenar e recuperar arquivos e objetos de forma escalável, oferecendo diferentes classes de armazenamento conforme a necessidade de acesso aos dados.

**Aplicação na empresa:** Armazenar relatórios, documentos administrativos, arquivos operacionais e cópias de segurança dos dados.

**Benefícios esperados:**
- Redução da necessidade de expansão de equipamentos físicos de armazenamento.
- Possibilidade de automatizar políticas de armazenamento.
- Melhor organização e disponibilidade dos arquivos.

### Etapa 3 — Amazon RDS

**Serviço:** Amazon Relational Database Service (RDS).

**Foco:** Gerenciamento de banco de dados relacional.

**Descrição:** O Amazon RDS é um serviço gerenciado que facilita a configuração, operação e manutenção de bancos de dados relacionais na nuvem.

**Aplicação na empresa:** Centralizar as informações sobre medicamentos, estoque, vendas, fornecedores e movimentações comerciais.

**Benefícios esperados:**
- Redução do trabalho operacional de administração do banco de dados.
- Automatização de backups e tarefas de manutenção.
- Facilidade de dimensionamento dos recursos conforme a necessidade.

## 3. Integração entre os Serviços

A proposta prevê a utilização integrada dos três serviços:

1. O Amazon EC2 executará o sistema de gerenciamento da empresa.
2. O Amazon RDS armazenará e disponibilizará os dados estruturados utilizados pelo sistema.
3. O Amazon S3 armazenará documentos, relatórios e arquivos de backup.

Essa integração permitirá organizar a infraestrutura tecnológica em nuvem, contribuindo para a eficiência operacional e a otimização dos recursos.

## 4. Considerações sobre Custos

A redução de custos dependerá do dimensionamento adequado dos recursos, da frequência de utilização e das configurações adotadas.

A proposta considera a possibilidade de utilizar recursos sob demanda, selecionar classes de armazenamento apropriadas e reduzir atividades de manutenção de infraestrutura própria.

Não são apresentados valores de economia, pois não foi realizada uma implantação real nem uma medição de custos antes e depois da utilização dos serviços.

## 5. Documentação Oficial

- [Amazon EC2](https://aws.amazon.com/pt/ec2/)
- [Amazon S3](https://aws.amazon.com/pt/s3/)
- [Amazon RDS](https://aws.amazon.com/pt/rds/)
