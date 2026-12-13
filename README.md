# 📊 Power BI — Dashboards Didáticos

**Projetos práticos de Business Intelligence desenvolvidos para ensino em sala de aula nas Escolas MC**

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-2B579A?style=for-the-badge&logo=microsoft&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-107C41?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Dados](https://img.shields.io/badge/Dados-Fict%C3%ADcios-5D6D7E?style=for-the-badge)

---

## 📌 Sobre o repositório

Este repositório reúne dashboards de **Power BI** que idealizei, estruturei e ministro em workshops e cursos presenciais. Cada pasta representa um projeto completo — com arquivo `.pbix`, base de dados em Excel, documentação das regras de negócio e capturas de tela — organizado em **ordem crescente de complexidade**.

O foco é mostrar a evolução real de quem sai de uma planilha pronta até a construção de painéis gerenciais com tratamento de dados sujos, modelagem relacional, medidas DAX e recursos avançados de interatividade.

---

## 🗂️ Projetos disponíveis

| Projeto | Nível | Cenário | Principais recursos | Acesso |
| :--- | :---: | :--- | :--- | :---: |
| **01. Dashboard de RH** | 🟢 Introdutório | Mapeamento de colaboradores e folha salarial (CarSuper) | Tabela única, limpeza básica no Power Query, DAX (`CALCULATE`, `DIVIDE`, `ALL`), matriz com barras de dados | [Abrir projeto](./01-workshop-rh-introdutorio) |
| **02. Dashboard de Vendas** | 🟣 Avançado | Gestão comercial de rede com 3 lojas (SP, Niterói e Vitória) | Modelagem `1:N` (Fato × Dimensão), tratamento de base suja (localidade `pt-BR`, divisão de colunas), DAX (`SELECTEDVALUE`), **Tooltip personalizado** | [Abrir projeto](./02-curso-vendas-avancado) |

---

## 🖼️ Prévia dos dashboards

### 🟢 01 — Dashboard de RH (Workshop Introdutório)
Painel construído em workshop de 2 horas para responder perguntas sobre headcount, folha salarial, distribuição por departamento/faixa etária e histórico de contratações.

[![Dashboard RH](./01-workshop-rh-introdutorio/imagens/dashboard-rh.png)](./01-workshop-rh-introdutorio)

👉 **[Ver documentação completa, medidas DAX e arquivos do projeto](./01-workshop-rh-introdutorio)**

---

### 🟣 02 — Dashboard de Vendas (Curso Avançado)
Painel da aula 10 do curso de Power BI, reunindo ETL de uma base com erros propositais, relacionamento entre tabelas e página de tooltip dinâmico por produto.

<img src="./02-curso-vendas-avancado/imagens/dashboard-vendas-tooltip.gif" alt="Demonstração do Dashboard de Vendas e Tooltip Personalizado" width="100%" />

👉 **[Ver documentação completa, tratamento no Power Query e arquivos do projeto](./02-curso-vendas-avancado)**

---

## 📁 Estrutura do repositório

```text
powerbi-dashboards-didaticos/
├── README.md
├── 01-workshop-rh-introdutorio/
│   ├── README.md
│   ├── dashboard-rh.pbix
│   ├── dados/
│   └── imagens/
└── 02-curso-vendas-avancado/
    ├── README.md
    ├── dashboard-vendas.pbix
    ├── dados/
    └── imagens/
```

---

## ▶️ Como usar os arquivos

1. Clone o repositório ou baixe a pasta do projeto desejado:
   ```bash
   git clone [https://github.com/devgabrielbarreto/powerbi-dashboards-didaticos.git](https://github.com/devgabrielbarreto/powerbi-dashboards-didaticos.git)
   ```
2. Abra o arquivo `.pbix` correspondente no **Power BI Desktop** (gratuito para Windows).
3. Caso o Power BI solicite o caminho da fonte de dados, aponte para o arquivo `.xlsx` dentro da pasta `dados/` do respectivo projeto (*Transformar dados → Configurações da fonte de dados*).

---

## ⚠️ Sobre os dados

Todas as bases de dados presentes neste repositório são **100% fictícias**, criadas exclusivamente para fins didáticos e de demonstração. Nenhuma informação corresponde a pessoas, clientes ou empresas reais.

---

## 👨‍💻 Autor

**Gabriel Barreto** — Análise de Dados • Business Intelligence • IA Aplicada • Instrutor de Tecnologia

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gabrielbarretodev)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/devgabrielbarreto)
