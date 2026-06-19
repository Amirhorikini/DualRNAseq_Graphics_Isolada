# Interface de Análise Gráfica Avançada - Dual RNA-seq

Este diretório armazena o ecossistema independente de mineração visual e análise de enriquecimento funcional (GSA) para o projeto multifatorial de Dual RNA-seq (THP-1 + GM-CSF + *Candida albicans*). 

O pipeline funciona de forma desacoplada do fluxo bioinformático principal, consumindo diretamente as tabelas de consenso geradas na etapa estatística.

---

## 📐 Arquitetura de Pastas e Fluxo

```text
Analise_Grafica_Isolada/
├── resultados_graficos/      # Outputs visuais gerados de alta resolução (.png)
├── generate_plots.R          # Script mestre de plotagem em R
└── README.md                 # Documentação técnica do ambiente


## 🔧 Funcionalidades do Script Principal (generate_plots.R)
O script centraliza a execução de três componentes analíticos avançados, cada um configurado para processar as três comparações definidas (Opção A, B e C) automaticamente.

### 1. Volcano Plot Premium (Mineração de Precisão)
- **Base Analítica**: Integra resultados do DESeq2 e EdgeR.
- **Configuração Automática**: Utiliza os arquivos gerados na etapa de análise diferencial ('resultados/analise_diferencial/').
- **Visualização**:
    - Destaque automático dos top 10 genes UP e 10 genes DOWN mais significativos.
    - Escala de cor consistente e thresholds rigorosos (log2FC > 1 e p-adj < 0.05).
    - Cores temáticas: Laranja (#d95f02) para UP, Azul (#1b7cfa) para DOWN.

### 2. Heatmap Clustered Z-Score (Visualização de Perfil)
- **Base Analítica**: Matriz de expressão normalizada (Z-score) baseada em Log2FC.
- **Configuração Automática**: Processa o log2FC de todas as comparações disponíveis.
- **Visualização**:
    - Agrupamento hierárquico (Row & Column Clustering).
    - Escala de cores divergente (Azul-Branco-Laranja) para fácil interpretação de magnitude.
    - Limite automático de genes exibidos (oculta nomes se >40 genes para clareza).

### 3. GSA Enrichment (fGSEA - Pathways Funcionais)
- **Base Analítica**: Ranks baseados em log2FC e p-ajustado (GSE62559/KEGG).
- **Configuração Automática**: Integra ranks dos arquivos de análise diferencial.
- **Visualização**:
    - Enriquecimento de vias KEGG (CP:KEGG).
    - Gráfico de barras horizontais com NES (Normalized Enrichment Score).
    - Destaque de vias com padj < 0.05, separadas por direção (UP/DOWN).