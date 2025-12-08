<!-- CAPA DO PROJETO -->
<p align="center">
  <img src="https://github.com/wellitonrocha/projeto-analise-vendas-powerbi/blob/main/imagens/Capa.jpg" width="100%" />
</p>

---

# 📊 Análise de Vendas – Power BI  
### Projeto de Business Intelligence | Welliton Rocha

Este projeto apresenta uma análise completa de vendas, metas, desempenho por produto e performance da equipe comercial.  
Desenvolvido em **Power BI**, o dashboard transforma dados brutos em indicadores estratégicos e insights claros para tomada de decisão.

---

# 🚀 Objetivo do Projeto

Criar uma solução visual e interativa para monitorar:

- Faturamento mensal e anual  
- Cumprimento de metas  
- Desempenho por produto e linha  
- Performance dos vendedores  
- Tendências e variações relevantes  

A entrega final inclui dashboard completo, documentação e modelo de dados estruturado.

---

# 🧩 Modelagem do Banco de Dados

Modelo estrela com tabelas fato e dimensões bem definidas:

<p align="center">
  <img src="https://github.com/wellitonrocha/projeto-analise-vendas-powerbi/blob/main/imagens/Relacionamento%20Tabelas.jpg" width="85%" />
</p>

### **Tabelas Fato**
- **f_Vendas** → Quantidade, valor unitário, produto, vendedor  
- **f_Metas** → Metas mensais por vendedor  

### **Tabelas Dimensão**
- **d_Produto** → Produto, grupo, linha  
- **d_Vendedor** → Equipe, supervisor, gerente  
- **d_Calendario** → Estrutura completa de datas  

---

# 📌 Principais KPIs Monitorados

### **Visão Geral**
- Faturamento Total  
- Total de Vendas (NFe)  
- Ticket Médio  
- Qtd. de Produtos Vendidos  
- Meta x Realizado  
- % Atingimento da Meta  
- Evolução Mensal (Faturamento x Qtd Vendas)  
- Faturamento por Linha de Produtos  
- Participação por Grupo  
- Filtros gerais: ano, mês, equipe, linha e produtos  

### **Produtos**
- Faturamento por produto  
- Quantidade vendida  
- Ticket médio  
- % Participação no faturamento  
- Top 10 Produtos  
- Bottom 10 Produtos  
- Filtros: ano e mês  

### **Vendedores**
- Ranking por Faturamento  
- Atingimento individual da meta  
- % Meta  
- Desvio em R$  
- Comparativo entre equipes (online, varejo e distribuidoras)  
- Filtros: ano, mês, equipe, gerente, supervisor, linha e produto  

---

# 🖥 Dashboard — Visual Completo

## ⭐ Aba 1 — Visão Geral
<p align="center">
  <img src="https://github.com/wellitonrocha/projeto-analise-vendas-powerbi/blob/main/imagens/Aba%201.jpg" width="90%" />
</p>

---

## 📦 Aba 2 — Produtos
<p align="center">
  <img src="https://github.com/wellitonrocha/projeto-analise-vendas-powerbi/blob/main/imagens/Aba%202.jpg" width="90%" />
</p>

---

## 👥 Aba 3 — Vendedores
<p align="center">
  <img src="https://github.com/wellitonrocha/projeto-analise-vendas-powerbi/blob/main/imagens/Aba%203.jpg" width="90%" />
</p>

---

# 🔗 Link Público do Dashboard (Power BI Online)

👉 **Acessar relatório completo:**  
https://app.powerbi.com/view?r=eyJrIjoiYmVkY2Q4ZjItZjdiMC00MGZmLTkwNDktN2NiNDE2YzEzMDY5IiwidCI6Ijk0MDc0NzExLTc1MmMtNDA5My04M2ZiLTIzMGJhMzJlMTVhMSJ9

---

# 🎨 Design Visual  

Os backgrounds e elementos gráficos utilizados no relatório foram desenvolvidos por mim no **Figma**, garantindo uma identidade visual moderna, limpa e totalmente personalizada.  
Todo o material visual utilizado no Power BI está organizado na pasta **`/ativos`**, incluindo versões exportadas e arquivos originais que compõem o layout final do dashboard.

---

# 🧠 Principais Medidas DAX Utilizadas

### **Faturamento**
```DAX
Faturamento = 
SUMX(
    f_Vendas,
    f_Vendas[QtdItens] * f_Vendas[ValorUnitario]
)
```
### **% Participação Produto**
```DAX
% Participação Produto = 
DIVIDE(
    [Faturamento],
    CALCULATE([Faturamento], ALL(d_Produto))
)
```
### **Desvio Meta**
```DAX
Desvio Meta = 
[Faturamento] - [Valor Meta]
```
### **% Atingimento da Meta**
```DAX
% Atingimento da Meta =
DIVIDE(
    [Faturamento],
    [Valor Meta]
)
```
### **Qtd Itens Vendidos**
```DAX
Qtd Itens Vendidos = SUM(f_Vendas[QtdItens])
```
### **Qtd Produtos Distintos**
```DAX
Qtd Produtos = DISTINCTCOUNT(f_Vendas[cdProduto])
```
### **Total Vendas (NFe)**
```DAX
Total Vendas = DISTINCTCOUNT(f_Vendas[NFe])
```
### **Ticket Médio**
```DAX
Ticket Medio =
DIVIDE(
    [Faturamento],
    [Total Vendas]
)
```
### **Valor Meta**
```DAX
Valor Meta = SUM(f_Metas[ValorMeta])
```
---

# 🛠 Tecnologias Utilizadas

- Power BI
- DAX
- Power Query
- Modelagem Dimensional
- Excel
- Figma (design visual)

---

# 📫 Contato

Autor: Welliton da Rocha
🔗 LinkedIn: https://www.linkedin.com/in/welliton-rocha-data-analytics
