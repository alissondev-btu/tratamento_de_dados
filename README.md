# README

Este projeto consiste em um notebook Python que realiza análise de vendas utilizando a biblioteca **pandas**. O código lê uma planilha Excel (`Vendas.xlsx`) e calcula métricas importantes de faturamento, exibindo os resultados de forma organizada.

## 📊 Funcionalidades do Código

### 1. **Leitura do arquivo Excel**
O notebook inicia importando a biblioteca `pandas` e carregando os dados de vendas a partir do arquivo `Vendas.xlsx`:
```python
import pandas as pd
arquivo = pd.read_excel('Vendas.xlsx')
display(arquivo)
```
Isso exibe a tabela completa com todos os registros da planilha.

### 2. **Cálculo do faturamento total**
O código soma todos os valores da coluna **Valor Final** para obter o total faturado:
```python
faturamento_total = arquivo['Valor Final'].sum()
print(f'Faturamento Total: R$ {faturamento_total:.2f}')
```

### 3. **Faturamento por loja**
Agrupa os dados por **ID Loja** e calcula o faturamento total de cada unidade:
```python
faturamento_por_loja = arquivo[['ID Loja', 'Valor Final']].groupby("ID Loja").sum()
display(faturamento_por_loja)
```

### 4. **Faturamento por produto**
Gera uma tabela com faturamento detalhado por **loja** e **produto**:
```python
faturamento_por_produto = arquivo[["ID Loja","Produto", "Valor Final"]].groupby(["ID Loja", "Produto"]).sum()
display(faturamento_por_produto)
```

## 📂 Arquivos Necessários
- **main.ipynb** — notebook com o código de análise.
- **Vendas.xlsx** — planilha de entrada contendo os dados de vendas.

## 🚀 Como Executar
1. Certifique-se de ter o Python instalado.
2. Instale a biblioteca necessária:
```bash
pip install pandas
```
3. Abra o arquivo `main.ipynb` com Jupyter Notebook ou VS Code.
4. Execute as células para gerar os relatórios.

## ✔️ Resultado
Ao final da execução, você terá:
- Uma visualização completa da base de vendas.
- O faturamento total da empresa.
- O faturamento separado por loja.
- O faturamento detalhado por produto e por loja.

---
Se quiser, posso complementar com gráficos, melhorias no código ou instruções adicionais.

