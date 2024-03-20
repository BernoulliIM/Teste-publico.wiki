Dados Importantes para a Conexão:
- Servidor: SBHLOUSQLDL01\SQLSERVER
- Banco de Dados: DB_DLK_INTMERCDB
- Autenticação: A autenticação deve ser feita usando as credenciais do usuário do Windows.

Passos para Conexão via Python:

1. Primeiramente, é necessário estabelecer a conexão com o banco de dados. Isso pode ser feito utilizando a biblioteca pyodbc. Garanta que esta biblioteca esteja disponível no seu ambiente Python. Além disso, você precisará da biblioteca pandas para manipulação dos dados. Aqui está o código inicial para estabelecer a conexão:

```python
import pyodbc
import pandas as pd

cnxn = pyodbc.connect('Driver=SQL Server;Server=SBHLOUSQLDL01\SQLSERVER;Database=DB_DLK_INTMERCDB;Trusted_Connection=yes;')
cursor = cnxn.cursor()
```

2. A seguir, você deve preparar e executar a consulta SQL. Substitua `{tabela}` pelo nome real da tabela que você deseja consultar no banco de dados. A consulta exemplo seleciona todos os registros da tabela onde o `status_versao = 1`.

```python
query = "SELECT * FROM {tabela} WHERE status_versao = 1"
cursor.execute(query)
```

3. Com a consulta executada, os dados retornados são então coletados e organizados em um DataFrame do pandas. Este passo facilita a manipulação e análise dos dados:

```python
rows = cursor.fetchall()
columns = [desc[0] for desc in cursor.description]
mapping_df = pd.DataFrame.from_records(rows, columns=columns)
```

4. É importante fechar a conexão com o banco de dados após a finalização da coleta de dados para evitar quaisquer problemas de segurança ou de desempenho.

```python
cnxn.close()
```

5. Por último, você pode visualizar os dados obtidos exibindo o DataFrame:

```python
print(mapping_df)
```

Resultado Esperado:
Seguindo estes passos, você obterá um DataFrame que contém os dados da tabela selecionada, de acordo com o critério especificado na consulta SQL. Este método fornece uma maneira eficiente de conectar-se diretamente ao banco de dados, executar consultas e trabalhar com os resultados usando Python.