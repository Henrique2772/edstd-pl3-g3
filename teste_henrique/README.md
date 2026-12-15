# Teste do Henrique: Gold + Dashboards

Versão de teste da camada Gold (modelo híbrido) e dos dashboards, para o grupo ver antes de passar para as pastas oficiais.

Ordem de execução (depois de toda a Silver e do `notebooks/grupo/silver_mapas_grupo.ipynb`):
1. `notebooks/grupo/gold_dimensoes.ipynb` (já na pasta oficial `notebooks/grupo/` do repositório): as 7 dimensões conformes (`dim_calendario`, `dim_ipca_mensal`,
   `dim_categoria_produto`, `dim_localizacao`, `dim_produto`, `dim_vendedor`, `dim_perfil_encomenda`), cada uma com o registo `-1`;
2. as tabelas de factos de cada elemento, por qualquer ordem: `gabriel/3.gold_superstore`, `diogo/4.gold_dataco`,
   `enzo/3.gold_olist_inmet`, `bruno/4.gold_marketing`, `quevin/3.gold_precos`; a do Henrique já está na pasta oficial (`notebooks/henrique/5.gold_avaliacoes.ipynb`);
3. `notebooks/grupo/dashboards.ipynb`: gera os dashboards a partir só das tabelas Gold.

As tabelas ficam na base `gold` (`hdfs://hdfs-nn:9000/warehouse/gold.db/`).

Dashboards: abrir `dashboards/index.html` no browser (o `plotly.min.js` tem de ficar na mesma pasta).
