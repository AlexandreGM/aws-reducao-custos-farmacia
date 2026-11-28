# Etapa 1 — Implementação proposta do Amazon EC2

**Empresa:** FarmaVida Distribuidora e Farmácia LTDA

**Serviço:** Amazon Elastic Compute Cloud (EC2)

**Foco:** Computação em nuvem.

## 1. Descrição do Serviço

O Amazon EC2 é um serviço de computação em nuvem que disponibiliza capacidade computacional por meio de instâncias virtuais, permitindo executar aplicações e sistemas sem a necessidade de manter servidores físicos próprios.

## 2. Problema Identificado

A FarmaVida possui a necessidade de executar seu sistema de gerenciamento de estoque, vendas e operações administrativas.

A manutenção de servidores físicos pode gerar custos com aquisição de equipamentos, energia elétrica, manutenção e atualização da infraestrutura.

## 3. Solução Proposta

Propõe-se utilizar o Amazon EC2 para hospedar o sistema de gerenciamento da empresa.

A aplicação será executada em uma instância virtual configurada de acordo com os requisitos de processamento, memória e armazenamento necessários.

A instância será integrada à rede virtual da AWS (VPC), com regras de segurança específicas para controlar as conexões permitidas.

## 4. Aplicação no Cenário da Empresa

O sistema hospedado no EC2 permitirá que os funcionários realizem consultas e operações relacionadas ao estoque, vendas e administração.

A aplicação também realizará comunicação com o Amazon RDS para consultar e atualizar informações do banco de dados.

## 5. Benefícios Esperados

- Redução da dependência de servidores físicos.
- Flexibilidade na utilização dos recursos computacionais.
- Possibilidade de dimensionar a capacidade conforme a demanda.
- Maior facilidade de expansão da infraestrutura.
- Possibilidade de otimizar os custos por meio da escolha adequada das instâncias e modalidades de contratação.

## 6. Estratégia de Redução de Custos

A proposta considera a escolha de instâncias compatíveis com a demanda da empresa, evitando a contratação de capacidade computacional excessiva.

Também poderá ser utilizado o Auto Scaling, quando necessário, para ajustar automaticamente a quantidade de instâncias conforme a utilização do sistema.

A modalidade de cobrança deverá ser escolhida considerando o tempo de utilização e a previsibilidade da demanda.

## 7. Considerações

A utilização do Amazon EC2 é uma proposta para modernizar a infraestrutura tecnológica da FarmaVida.

Os benefícios financeiros dependerão do dimensionamento, da configuração e do acompanhamento dos recursos utilizados.

Não houve implantação real nem medição de economia financeira nesta etapa.

## 8. Referência

[Documentação oficial do Amazon EC2 — AWS](https://aws.amazon.com/pt/ec2/)
