# Segmentação de clientes de cartão de crédito com PCA e K-Means

Análise exploratória de padrões de comportamento em uma base com 8.950 clientes e 17 variáveis. O PCA reduz as variáveis a 5 componentes (79,78% da variância) e o K-Means agrupa os clientes em 5 perfis.

![Grupos de clientes no espaço PCA](images/distribuicao_clusters.png)

## Etapas

1. Análise exploratória
2. Preenchimento dos valores vazios com a mediana
3. Transformação `log1p` nas variáveis com assimetria maior que 1
4. Padronização com `StandardScaler`
5. PCA
6. K-Means sobre os 5 primeiros componentes

## Perfis encontrados

Descrições baseadas nas medianas de cada grupo.

| Perfil | Clientes | Característica | Possível ação |
|---|---|---|---|
| Alto Volume de Compras | 21,1% | Maiores compras e limite, em geral sem saques | Relacionamento e retenção |
| Parcelados com Baixo Saldo | 21,1% | Predomínio de parcelamento, em geral sem saques | Fidelização |
| Baixa Utilização | 16,8% | Poucas compras e pouco saldo | Campanha de reativação |
| Concentrados em Saques | 26,0% | Em geral sem compras, com saques expressivos | Investigar o uso de saques |
| Saldo e Saques Elevados | 15,0% | Maiores saldos e saques, também com compras | Análise de risco de crédito |

As ações são hipóteses e não foram testadas.

## Direção das variáveis

![PCA com os vetores das variáveis](images/pca_variaveis.png)

## Limitações

- A segmentação é exploratória e não indica inadimplência.
- A maior Silhouette foi com K=2 (0,31). K=5 (0,28) foi escolhido para detalhar os perfis, e os grupos se sobrepõem.
- Os gráficos mostram só PC1 e PC2 (56% da variância), mas o agrupamento usa 5 componentes.
- Dos 313 vazios em `MINIMUM_PAYMENTS`, 240 são de clientes com `PAYMENTS` igual a zero. O preenchimento com a mediana pode ser revisto.
- `CASH_ADVANCE_FREQUENCY` passa de 1 em 8 clientes.
- Em 19 clientes, `PURCHASES` não é igual à soma das compras à vista e parceladas.

## Como executar

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Baixe a base, salve como `data/CC GENERAL.csv` e execute o notebook a partir da pasta em que ele está.

## Dicionário de dados

Base: [Credit Card Dataset for Clustering](https://www.kaggle.com/datasets/arjunbhasin2013/ccdata). A coluna `CUST_ID` identifica o cliente e não entra na análise.

| Grupo | Coluna | Significado |
|---|---|---|
| Saldo e limite | `BALANCE` | Saldo na conta do cartão |
| | `BALANCE_FREQUENCY` | Frequência de atualização do saldo (0 a 1) |
| | `CREDIT_LIMIT` | Limite de crédito |
| | `TENURE` | Tempo como cliente do cartão, em meses (6 a 12 nesta base) |
| Compras | `PURCHASES` | Valor total em compras |
| | `ONEOFF_PURCHASES` | Valor em compras à vista |
| | `INSTALLMENTS_PURCHASES` | Valor em compras parceladas |
| | `PURCHASES_FREQUENCY` | Frequência de compras (0 a 1) |
| | `ONEOFF_PURCHASES_FREQUENCY` | Frequência de compras à vista (0 a 1) |
| | `PURCHASES_INSTALLMENTS_FREQUENCY` | Frequência de compras parceladas (0 a 1) |
| | `PURCHASES_TRX` | Número de transações de compra |
| Saques | `CASH_ADVANCE` | Valor sacado com o cartão de crédito |
| | `CASH_ADVANCE_FREQUENCY` | Frequência de saques |
| | `CASH_ADVANCE_TRX` | Número de transações de saque |
| Pagamentos | `PAYMENTS` | Valor pago pelo cliente |
| | `MINIMUM_PAYMENTS` | Valor mínimo de pagamentos do cliente |
| | `PRC_FULL_PAYMENT` | Percentual de pagamento integral (0 a 1) |
