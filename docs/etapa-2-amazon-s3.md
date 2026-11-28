# Etapa 2 — Implementação proposta do Amazon S3

**Empresa:** FarmaVida Distribuidora e Farmácia LTDA

**Serviço:** Amazon Simple Storage Service (S3)

**Foco:** Armazenamento de objetos em nuvem.

## 1. Descrição do Serviço

O Amazon S3 é um serviço de armazenamento de objetos da AWS que permite armazenar e recuperar arquivos e dados de maneira escalável.

Sua estrutura utiliza buckets para organizar os objetos armazenados, permitindo diferentes configurações de acesso, segurança e gerenciamento.

## 2. Problema Identificado

A FarmaVida necessita armazenar documentos administrativos, relatórios operacionais, arquivos de fornecedores e cópias de segurança.

A utilização exclusiva de equipamentos locais pode gerar limitações de capacidade, custos de manutenção e riscos relacionados à perda de informações.

## 3. Solução Proposta

Propõe-se utilizar o Amazon S3 como solução de armazenamento de arquivos e documentos da empresa.

Serão criados buckets para organizar os documentos conforme sua finalidade, considerando políticas de acesso e proteção das informações.

## 4. Aplicação no Cenário da Empresa

O Amazon S3 poderá armazenar:

- Relatórios de vendas e estoque.
- Documentos administrativos.
- Arquivos relacionados a fornecedores.
- Documentos operacionais.
- Cópias de segurança de arquivos e dados exportados dos sistemas.

## 5. Estratégia de Redução de Custos

A proposta considera a utilização de diferentes classes de armazenamento, de acordo com a frequência de acesso aos arquivos.

Arquivos consultados frequentemente poderão permanecer no S3 Standard, enquanto documentos históricos poderão ser direcionados para classes de menor custo, conforme os requisitos de recuperação.

Também poderão ser utilizadas regras de S3 Lifecycle para automatizar a movimentação dos objetos entre classes de armazenamento.

## 6. Segurança e Proteção dos Dados

Serão consideradas as seguintes medidas:

- Bloqueio de acesso público aos buckets.
- Gerenciamento de permissões por meio do AWS IAM.
- Criptografia dos objetos armazenados.
- Versionamento de arquivos importantes.
- Controle de acesso conforme a necessidade de cada aplicação ou usuário.

A proteção dos dados pessoais deverá observar os princípios e requisitos da Lei Geral de Proteção de Dados (LGPD).

## 7. Benefícios Esperados

- Redução da dependência de equipamentos físicos de armazenamento.
- Maior flexibilidade na capacidade de armazenamento.
- Melhor organização dos documentos empresariais.
- Possibilidade de automatizar políticas de armazenamento.
- Proteção e recuperação de arquivos conforme as configurações adotadas.

## 8. Considerações

A utilização do Amazon S3 representa uma proposta de modernização do armazenamento de arquivos da FarmaVida.

A economia dependerá do volume armazenado, da classe escolhida, da frequência de acesso e dos custos de transferência e recuperação dos dados.

Não houve implantação real nem medição de economia financeira nesta etapa.

## 9. Referências

- [Amazon S3 — AWS](https://aws.amazon.com/pt/s3/)
- [Classes de armazenamento do Amazon S3](https://aws.amazon.com/pt/s3/storage-classes/)
- [Gerenciamento do ciclo de vida do Amazon S3](https://docs.aws.amazon.com/pt_br/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
