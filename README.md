# Painel de Manutenção & Confiabilidade (Tableau)

Painel interativo desenvolvido em **Tableau** para acompanhamento de indicadores-chave de **Gestão da Manutenção e Confiabilidade** de frota/ativos industriais, com foco em **Disponibilidade**, **MTBF**, **MTTR**, **Árvore de Paradas (Drill-Down)** e **Matriz de Confiabilidade por Quadrantes**.

![Preview do Painel de Manutenção e Confiabilidade](./assets/preview-painel.jpg)

> **Arquivo pronto para abrir:** [`Painel_Manutencao.twbx`](./Painel_Manutencao.twbx) — pasta de trabalho empacotada já contendo a extração de dados (`.hyper`), sem necessidade de configurar banco de dados local.

---

## Visão Geral do Painel

O painel foi estruturado para permitir uma leitura rápida do desempenho global da manutenção e investigação detalhada até o nível de equipamento e tipo de intervenção:

### 1. Controles e Parâmetros Dinâmicos (Topo)
- **Data Início / Data Fim:** recorte dinâmico do período de análise (`P_Data Inicio` e `P_Data Fim`).
- **Meta de Disponibilidade (%):** linha de referência ajustável para a matriz de confiabilidade (padrão: `85,0%`).
- **Meta de MTBF (h):** linha de referência ajustável para classificar equipamentos por frequência de falhas (padrão: `100 h`).

### 2. Cards de KPIs Executivos
| Indicador | Descrição | Cálculo no Tableau |
| :--- | :--- | :--- |
| **Disponibilidade Global (%)** | Percentual do tempo calendário em que os ativos estiveram disponíveis para operação | `1 - (Tempo Total de Parada / Horas Calendário)` |
| **MTBF (h)** | *Mean Time Between Failures* — tempo médio de operação entre falhas corretivas | `(Horas Calendário - Tempo em Corretivas) / Qde de Falhas` |
| **MTTR (h)** | *Mean Time To Repair* — tempo médio de reparo por falha corretiva | `Tempo em Corretivas / Qde de Falhas` |

### 3. Visualizações Interativas
- **Árvore de Paradas e Intervenções (Drill-Down Tree):** navegação hierárquica interativa por **Família de Equipamento → Tag do Equipamento → Tipo de Evento**, alternando entre quantidade de intervenções e tempo de parada (h). Clicar nos nós filtra dinamicamente os KPIs e os demais gráficos.
- **Matriz de Confiabilidade (Disponibilidade × MTBF):** gráfico de dispersão por equipamento (tamanho da bolha proporcional às horas paradas) segmentado em 4 quadrantes a partir das metas configuradas:
  - **Q1 • Excelência:** Alta Disponibilidade / Alto MTBF
  - **Q2 • Falhas Frequentes:** Alta Disponibilidade / Baixo MTBF
  - **Q3 • Paradas Longas:** Baixa Disponibilidade / Alto MTBF
  - **Q4 • Crítico:** Baixa Disponibilidade / Baixo MTBF
- **Intervenções por Tipo de Manutenção:** gráfico de barras horizontais ordenado por volume de Ordens de Serviço (OS), com filtro cruzado ao clicar em uma barra.

---

## Base de Dados

Os dados empacotados na extração `.hyper` correspondem a registros de **Ordens de Serviço (`ordem_de_servico`)**, incluindo:
- Identificação do ativo: `tag_equipamento`, `tipo_equipamento`
- Classificação da manutenção: `tipo_evento` (ex.: Corretiva, Preventiva), `tipo_manutencao`
- Janela de parada: `data_entrada`, `hora_entrada`, `data_saida`, `hora_saida`
- Telemetria/uso: `km_atual`, `hr_atual`

---

## Como Abrir e Explorar

1. Baixe o arquivo [`Painel_Manutencao.twbx`](./Painel_Manutencao.twbx) neste repositório.
2. Abra o arquivo utilizando:
   - **Tableau Desktop** (recomendado), ou
   - **Tableau Reader** (gratuito para visualização local de arquivos `.twbx`).
3. Acesse a aba **`Painel 1`** para interagir com os filtros, parâmetros de meta e a árvore de drill-down.

> *Observação:* a árvore hierárquica utiliza a extensão oficial *sandboxed* **Drill-Down Tree** do Tableau Exchange (`extensions.tableauusercontent.com`), portanto requer conexão com a internet para renderizar esse componente.

---

## Estrutura do Repositório

```text
.
├── assets/
│   └── preview-painel.jpg   # Captura de tela do painel
├── Painel_Manutencao.twbx   # Pasta de trabalho empacotada do Tableau (com extração .hyper)
└── README.md                # Documentação do projeto
```

---

## Autor

**Juan Raposo** — [GitHub](https://github.com/Juanvdr)
