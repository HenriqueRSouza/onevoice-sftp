# Documentação --- Pipeline de Extração e Envio de Relatório NBS (Databricks)

## Objetivo

Este pipeline executado no Databricks automatiza:

1.  Login na API do portal NBS
2.  Download de relatório CSV
3.  Tratamento e padronização dos dados
4.  Salvamento local do arquivo
5.  Envio via SFTP
6.  Publicação na área de landing do Data Lake

------------------------------------------------------------------------

## Fluxo do Processo

API → Download CSV → Pandas → Tratamento → SFTP → Spark → Data Lake

------------------------------------------------------------------------

## Dependências

-   os
-   requests
-   pandas
-   datetime
-   paramiko
-   pyspark
-   dbutils (Databricks)

------------------------------------------------------------------------

## Etapas

### 1. Definição de datas

Define a data de execução e o intervalo do relatório.

### 2. Autenticação

Realiza login na API e obtém Bearer Token.

### 3. Download do relatório

Baixa CSV utilizando filtros de período.

### 4. Tratamento dos dados

-   Remove colunas vazias
-   Substitui ";" por "\|"
-   Converte floats inteiros para int

### 5. Salvamento local

Gera arquivo: input/YYYYMMDD_BR_NBS/YYYYMMDD_BR_NBS.csv

### 6. Envio SFTP

Envia arquivo para servidor externo usando Paramiko.

### 7. Conversão Spark

Converte pandas → Spark DataFrame.

### 8. Publicação no Data Lake

Salva arquivo final em: mnt/landing/nbs/sftp/output/

------------------------------------------------------------------------

## Função de Tratamento

``` python
def substituir_ponto_virgula_e_remover_colunas(df):
    df = df.loc[:, df.columns.str.strip() != '']
    df = df.applymap(lambda x: x.replace(';', '|') if isinstance(x, str) else x)
    for col in df.select_dtypes(include=['float']).columns:
        if (df[col] % 1 == 0).all():
            df[col] = df[col].astype(int)
    return df
```

------------------------------------------------------------------------

## Estrutura de Pastas

    input/
    mnt/landing/nbs/sftp/output/

------------------------------------------------------------------------

## Boas práticas recomendadas

-   Usar Secrets para credenciais
-   Implementar logs estruturados
-   Adicionar retry de requisições
-   Validar schema do CSV

------------------------------------------------------------------------

## Resultado esperado

-   CSV tratado
-   Enviado via SFTP
-   Disponível no Data Lake
-   Pronto para consumo analítico
