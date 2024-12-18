# Documentação projeto: controle financeiro

**Descrição do projeto:**
É necessário realizar a migração de um controle financeiro feito em planilha para um banco de dados.

## Informações que serão processadas

**1. Controle financeiro:**
Consiste no controle de entrada e saida de caixa como por exemplo: Salário, Financiamento, Cartão de Crédio, etc.

Será criada uma tabela chamada: **tab_controleFinanceiro** com as seguintes colunas:
1. periodo
2. nome
3. categoria
4. tipo
5. valor

**ELT**

Será carregado um arquivo .csv que será alimentado manualmente. Os dados serão carregados em uma stage chamada stg_tab_controleFinanceiro todos os campos desta tabea serão varchar. 
O seguinte passo será enviar os dados para a psa onde a tabela se chamará psa_tab_controleFinanceiro. Na tabela psa_tab_controleFinanceiro os campos terão definições diferentes:

1. periodo => date
2. nome => varchar
3. categoria => varchar
4. tipo => varchar
5. valor => numeric

**Validações:**

1. Nenhum campo pode ser nulo
2. Cada campo poderá receber apenas parametros pré cadastrados

**Parametros:**

Os parametros aceitos na inserção dos dados serão armazenados em uma tabela de metadados chamada: tab_param que estará no schema tech.
A tabela tab_param terá as seguintes colunas:
1. nome_tabela
2. dicionario
3. status

A coluna nome_tabela será o nome da tabela que o metadados esta referenciando.

A coluna dicionario terá as informações necessárias para validação da inserção [nomes, categorias e tipos].

A ultima coluna será um flag [sim,nao] para indicar se deverá ser feito validação com base no dicionario.

**Tabela final**

Após carregamento dos dados no schema psa será necessário carregar os dados no schema dmt onde será usado para leitura de dados via dashboard.

A tabela final terá o nome de tab_controleFinanceiro.

















































