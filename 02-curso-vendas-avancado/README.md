# 📈 Dashboard de Vendas — Curso de Power BI (nível avançado)

**Gestão de vendas • Modelagem • Power Query • DAX • Tooltip personalizado**

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-2B579A?style=for-the-badge&logo=microsoft&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-107C41?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Nível](https://img.shields.io/badge/N%C3%ADvel-Avan%C3%A7ado-6C3483?style=for-the-badge)
![Dados](https://img.shields.io/badge/Dados-Fict%C3%ADcios-5D6D7E?style=for-the-badge)

---

## 📌 Sobre o projeto

Dashboard da **aula 10** do curso de Power BI que idealizei, estruturei e ministro nas **Escolas MC**. Ele reúne o que foi ensinado ao longo do curso: tratamento de uma base com problemas reais, modelagem com duas tabelas, medidas DAX e uma página de tooltip personalizada.

O cenário é o de uma rede com três lojas (**São Paulo**, **Niterói** e **Vitória**) que precisa acompanhar faturamento, comissão e ticket médio por loja, forma de pagamento, produto e período.

---

## 🖼️ Prévia

### 🎬 Demonstração interativa (Tooltip personalizado em ação)

Passe o mouse sobre os produtos no gráfico para visualizar o desempenho mensal detalhado de forma dinâmica:

<p align="center">
  <img src="./imagens/dashboard-vendas-tooltip.gif" alt="Demonstração do Dashboard de Vendas e Tooltip Personalizado" width="100%" />
</p>

> *Nota: Caso o GIF acima demore a carregar ou não seja exibido corretamente na sua conexão, confira as capturas estáticas logo abaixo.*

### 📸 Capturas estáticas

**Visão geral do Dashboard de Vendas:**

![Dashboard de Vendas](./imagens/dashboard-vendas.png)

**Detalhe do Tooltip personalizado** *(exibido ao passar o mouse sobre um produto)*:

![Tooltip personalizado](./imagens/dashboard-vendas-tooltip.png)

---

## ❓ O que o dashboard responde

| Pergunta de negócio | Visual utilizado |
| :--- | :--- |
| Quanto foi faturado, qual a comissão e qual o ticket médio? | Cartões |
| Qual loja vende mais? | Gráfico de colunas |
| Qual a participação de cada forma de pagamento? | Gráfico de pizza |
| Quais produtos concentram o faturamento? | Gráfico de barras |
| Como o faturamento evoluiu mês a mês, comparado à média? | Gráfico de área com linha de média |
| Como filtrar tudo por cidade? | Segmentação (botões) |
| Qual o desempenho mensal de um produto específico? | Tooltip personalizado |

---

## 💡 Principais insights

* **R$ 40,11 Mi** faturados em **1.955 pedidos**, com ticket médio de **R$ 20,52 mil** e comissão de **R$ 2,01 Mi**.
* **São Paulo** lidera (R$ 16,0 Mi — 40%), seguida de **Niterói** (R$ 14,1 Mi — 35%) e **Vitória** (R$ 10,1 Mi — 25%).
* **Bolsa**, **Mochila** e **Mala** somam cerca de **69%** do faturamento. Só a **Bolsa** representa **32%**.
* **63%** do faturamento vem de **cartão de crédito** e **37%** de **transferência/PIX**.
* O melhor mês foi **março** (R$ 4,7 Mi) e o mais fraco, **novembro** (R$ 2,3 Mi), com média de **R$ 3,34 Mi/mês**.

---

## 🛠️ Tecnologias e recursos

| Recurso | Aplicação |
| :--- | :--- |
| **Power Query** | Limpeza, padronização e transformação da base |
| **Modelagem** | Tabela fato (`registroVendas`) ligada à dimensão (`lojas`) por relacionamento `1:N` |
| **DAX** | Medidas de faturamento, pedidos, ticket médio, comissão e produto selecionado |
| **Tooltip** | Página dedicada (`320×240`) vinculada ao gráfico de produtos |
| **Visualização** | Cartões, colunas, pizza, barras, área com linha de média e segmentação |
| **Excel** | Fonte de dados (`bd-vendas.xlsx`) |

---

## 🧹 Tratamento no Power Query

A base original vem "suja" de propósito, para ser tratada em aula:

| Problema encontrado | Tratamento |
| :--- | :--- |
| Coluna `Qtde/Preco Unit` com dois valores no mesmo campo (`"69/499,19"`) | Divisão em duas colunas: `Qtde` e `Preco Unit` |
| Preço com vírgula decimal | Conversão de tipo usando a localidade `pt-BR` |
| Produtos com maiúsculas e minúsculas misturadas (`BOLSA`, `FONE`) | Padronização do texto |
| Erro de digitação (`Malaa`) | Substituição de valor por `Mala` |
| Não existia coluna de faturamento | Nova coluna `Faturamento = Qtde × Preco Unit` |

> [!WARNING]
> **Ponto de atenção:** converter o preço sem informar a localidade `pt-BR` faz o Power Query ler `499,19` como `49919`. O faturamento total sairia como **R$ 2,08 bilhões** em vez de **R$ 40,11 milhões**. Esse é um dos erros mais comuns que o curso mostra.

---

## 🧮 Medidas DAX

```dax
Faturamento Total = SUM(registroVendas[Faturamento])

Nº de Pedidos = DISTINCTCOUNT(registroVendas[ID Pedido])

Ticket Médio = DIVIDE([Faturamento Total], [Nº de Pedidos])

Comissão = [Faturamento Total] * 0.05

Produto Selecionado =
SELECTEDVALUE(registroVendas[Produto], "Todos os produtos")
```

**Por que assim?**

* A medida não pode ter o mesmo nome da coluna `Faturamento`, por isso o nome `Faturamento Total`.
* `Ticket Médio` e `Comissão` dependem de `[Faturamento Total]`: se a regra mudar, altera-se em um lugar só.
* `DIVIDE` evita erro de divisão por zero.
* `SELECTEDVALUE` devolve o produto sob o mouse no tooltip e cai em `"Todos os produtos"` quando não há filtro.

---

## 📁 Estrutura da pasta

```text
02-curso-vendas-avancado/
├── README.md
├── dashboard-vendas.pbix
├── dados/
│   └── bd-vendas.xlsx
└── imagens/
    ├── dashboard-vendas-tooltip.gif
    ├── dashboard-vendas.png
    ├── dashboard-vendas-tooltip.png
    ├── dashboard-vendas.pdf
    └── template-layout.jpg
```

---

## ▶️ Como abrir

1. Baixe o arquivo `dashboard-vendas.pbix`.
2. Abra no **Power BI Desktop**.
3. Se solicitado, aponte a fonte de dados para `dados/bd-vendas.xlsx` (*Transformar dados → Configurações da fonte de dados*).

---

## 🗂️ Dados

Base **fictícia** com **1.955 pedidos** de 2023 e **3 lojas** (`registroVendas` e `lojas`), criada para fins didáticos. Nenhuma informação corresponde a clientes ou empresas reais.

---

## 🎓 Contexto

Este é o dashboard do **nível avançado** do curso. O nível introdutório (tabela única e DAX inicial) está em [`01-workshop-rh-introdutorio`](../01-workshop-rh-introdutorio).

⬅️ [Voltar para o índice do repositório](../README.md)

---

## 👨‍💻 Autor

**Gabriel Barreto** — Análise de Dados • Business Intelligence • IA Aplicada • Instrutor de Tecnologia

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gabrielbarretodev)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/devgabrielbarreto)