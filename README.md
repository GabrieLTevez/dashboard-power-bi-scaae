# Dashboard de Gestão de Eventos — SCAAE

Dashboard em **Power BI** para acompanhar inscrições, presença e ocupação de eventos (palestras, workshops, minicursos, hackathons e feiras de tecnologia), com análise por tipo de evento, por mês e por canal de divulgação.

> Os dados são **fictícios**, criados para estudo e portfólio.

## Objetivo

Transformar planilhas simples de eventos e inscrições em um painel que responde, de forma rápida, perguntas de gestão:

- Quantos eventos aconteceram e quantas pessoas se inscreveram?
- Qual a **taxa de presença** (presentes ÷ inscritos) e a **taxa de ocupação** (inscritos ÷ vagas)?
- Como as inscrições evoluem mês a mês?
- Quais tipos de evento têm melhor presença?
- Quais canais de divulgação trazem mais inscritos?
- Quais são os 5 eventos com mais inscritos?

## Resultados com os dados de exemplo

| Indicador | Valor |
|---|---|
| Eventos | 24 |
| Vagas | 4.120 |
| Inscritos | 3.956 |
| Presentes | 3.441 |
| Taxa de presença | 87,0% |
| Taxa de ocupação | 96,0% |
| Média de inscritos por evento | 164,8 |

**Inscritos por canal:** Instagram (1.348, 34%), Site (1.028, 26%), Indicação (632, 16%), UFU (552, 14%) e LinkedIn (396, 10%). O Instagram sozinho responde por mais de um terço das inscrições.

## O que o dashboard mostra

| Visual | Campos |
|---|---|
| 6 cartões de KPI | Total Eventos, Total Inscritos, Total Presentes, Taxa de Presença, Taxa de Ocupação, Média de Inscritos por Evento |
| Segmentação de dados | Tipo de evento |
| Colunas: inscritos por mês | Mês × Inscritos por Canal |
| Barras: presença por tipo | Tipo de evento × Taxa de Presença |
| Barras: inscritos por canal | Canal × Inscritos por Canal |
| Tabela: Top 5 eventos | Evento, Tipo e Inscritos, filtrada pelos 5 maiores |

O relatório tem uma página em formato vertical e usa um tema próprio (`SCAAE Clean Light`).

## Dados

Os arquivos estão na pasta [`dados/`](dados/):

| Arquivo | Conteúdo |
|---|---|
| `eventos.csv` | 24 eventos, com id, nome, tipo, data, cidade, vagas, inscritos e presentes |
| `inscricoes_por_canal.csv` | 60 registros de inscritos por mês e canal de divulgação |

No modelo, as tabelas se chamam `eventos` e `InscricoesPorCanal`.

## Como foi construído

1. **Importação** dos dois arquivos de dados no Power BI Desktop.
2. **Tratamento no Power Query:** `data` como Data, `vagas`, `inscritos` e `presentes` como Número Inteiro, e `mes` como Texto (formato `2025-03`).
3. **Modelagem:** criação de 8 medidas em DAX, com as taxas formatadas em porcentagem. O código completo está em [`docs/medidas-dax.md`](docs/medidas-dax.md).
4. **Visualização:** cartões, gráficos, tabela e segmentação, com nomes claros para cada visual e tema personalizado.

## Medidas DAX

```dax
Total Eventos = COUNTROWS ( eventos )
Total Inscritos = SUM ( eventos[inscritos] )
Total Presentes = SUM ( eventos[presentes] )
Total Vagas = SUM ( eventos[vagas] )
Taxa de Presença = DIVIDE ( [Total Presentes], [Total Inscritos] )
Taxa de Ocupação = DIVIDE ( [Total Inscritos], [Total Vagas] )
Média de Inscritos por Evento = DIVIDE ( [Total Inscritos], [Total Eventos] )
Inscritos por Canal = SUM ( InscricoesPorCanal[inscritos] )
```

## Estrutura do repositório

```
.
├── README.md
├── dashboard-eventos-scaae.pbix   # dashboard (abrir no Power BI Desktop)
├── dados/
│   ├── eventos.csv
│   └── inscricoes_por_canal.csv
└── docs/
    └── medidas-dax.md
```

## Como abrir

1. Instale o **Power BI Desktop** (Windows).
2. Baixe o repositório (**Code > Download ZIP**) ou clone:
   ```bash
   git clone <url-do-repositorio>
   ```
3. Abra o arquivo `dashboard-eventos-scaae.pbix` no Power BI Desktop.
4. Se os dados não carregarem, aponte as fontes para a pasta `dados/` do seu computador em **Transformar dados > Configurações da fonte de dados** e clique em **Atualizar**.

## Limitações conhecidas

- As tabelas `eventos` e `InscricoesPorCanal` não têm relacionamento. Por isso, a segmentação por tipo de evento filtra os cartões, a tabela e o gráfico de presença, mas **não** os gráficos de inscritos por mês e por canal.
- Os dados são de exemplo e não representam eventos reais.

## Próximos passos

- Criar uma tabela de calendário e relacionar as duas tabelas, para que os filtros funcionem em todos os visuais.
- Mover as medidas para uma tabela própria de medidas.
- Salvar o projeto também no formato PBIP, para versionar relatório e modelo como arquivos de texto.
- Adicionar uma segunda página com análise de eventos por período.

## Ferramentas

Power BI Desktop · DAX · Power Query · Git
