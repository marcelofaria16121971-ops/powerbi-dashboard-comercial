![Dashboard Comercial](dashboard_preview.png)

# 📊 Dashboard Comercial — Análise de Faturamento e Margem

Projeto de Business Intelligence desenvolvido no **Power BI Desktop** com foco em análise de desempenho comercial, evolução anual (YoY) e rentabilidade por produto.

## 🛠️ Etapas Técnicas Aplicadas
- **ETL no Power Query (Linguagem M):** Criação de tabela `dCalendario` dinâmica, empilhamento de bases anuais (*Append*) e cruzamento de custos (*Merge*).
- **Modelagem Dimensional:** Estruturação em **Esquema Estrela** (`1:*` com direção única) separando Tabelas Dimensão (`dCalendario`, `dProdutos`) e Tabela Fato (`fVendas`).
- **Inteligência de Negócio (DAX):** Criação de tabela dedicada `_Medidas` com métricas de Faturamento, Custo, Lucro Bruto, `Margem Bruta %` (`DIVIDE`), filtro fixo por filial (`CALCULATE`) e comparativo com ano anterior (`DATEADD`).
- **Storytelling Visual:** Layout em Z, segmentação de dados interativa e formatação condicional baseada em regras de meta de margem.
