# Arquitetura da Solução AWS

## Projeto: Redução de Custos em Farmácias

**Empresa:** FarmaVida Distribuidora e Farmácia LTDA

**Origem do projeto:** Desafio prático proposto pela DIO, no contexto do curso Desbravando a Nuvem com AWS.

## 1. Visão Geral

A arquitetura proposta tem como finalidade organizar os recursos tecnológicos da FarmaVida Distribuidora e Farmácia LTDA utilizando serviços de computação em nuvem da Amazon Web Services (AWS).

A solução será composta por três serviços principais: Amazon EC2, Amazon S3 e Amazon RDS, responsáveis, respectivamente, pela execução das aplicações, armazenamento de arquivos e gerenciamento do banco de dados.

## 2. Funcionamento da Arquitetura

O funcionamento proposto seguirá o seguinte fluxo:

1. O funcionário acessa o sistema de gerenciamento da empresa por meio de uma conexão segura.
2. A aplicação será executada em uma instância do Amazon EC2.
3. Quando houver necessidade de consultar ou atualizar informações de medicamentos, vendas e estoque, a aplicação realizará a comunicação com o Amazon RDS.
4. Os documentos administrativos, relatórios e arquivos de backup serão armazenados no Amazon S3.
5. A comunicação entre os componentes será controlada por mecanismos de rede e segurança da AWS.

## 3. Componentes de Rede e Segurança

Para organizar a infraestrutura, a proposta considera a utilização de uma Amazon VPC (Virtual Private Cloud), permitindo criar uma rede virtual isolada para os recursos.

Os componentes complementares serão:

- **VPC:** organiza a rede virtual da empresa na AWS.
- **Sub-redes:** permitem separar os recursos conforme sua finalidade.
- **Internet Gateway:** possibilita a comunicação com a internet quando necessária.
- **Security Groups:** controlam as conexões permitidas entre os recursos.
- **VPC Endpoint:** possibilita a comunicação privada com serviços compatíveis, como o Amazon S3.

O banco de dados será mantido em uma sub-rede privada, sem acesso direto pela internet. As conexões ao banco serão permitidas somente a partir da aplicação autorizada.

## 4. Diagrama da Arquitetura

```mermaid
flowchart TD
    A[Funcionários da FarmaVida]
    B[Conexão segura HTTPS]
    
    subgraph VPC["Rede Virtual AWS - VPC"]
        C[Amazon EC2<br/>Sistema da Farmácia]
        D[Amazon RDS<br/>Banco de Dados]
        E[Security Groups<br/>Controle de Acesso]
        
        C -->|Consultas e atualizações| D
        E -.-> C
        E -.-> D
    end
    
    F[Amazon S3<br/>Arquivos e Backups]
    
    A --> B
    B --> C
    C -->|Armazenamento via HTTPS| F
```

*Diagrama conceitual da arquitetura proposta. A comunicação com o S3 poderá utilizar um VPC Endpoint.*

## 5. Benefícios Esperados

A utilização integrada dos serviços poderá proporcionar:

- Redução da dependência de equipamentos físicos.
- Melhor organização dos dados empresariais.
- Facilidade de expansão dos recursos computacionais.
- Armazenamento escalável de documentos e arquivos.
- Maior controle sobre o acesso às informações.
- Redução de atividades operacionais relacionadas à manutenção da infraestrutura.

## 6. Considerações Técnicas

A arquitetura apresentada representa uma proposta de implementação, não uma infraestrutura efetivamente implantada.

A escolha dos recursos, configurações de segurança, dimensionamento e modalidades de contratação deverá considerar as necessidades reais da empresa e os custos envolvidos.

## 7. Referências Técnicas

- [Amazon VPC](https://aws.amazon.com/pt/vpc/)
- [Amazon EC2](https://aws.amazon.com/pt/ec2/)
- [Amazon S3](https://aws.amazon.com/pt/s3/)
- [Amazon RDS](https://aws.amazon.com/pt/rds/)
