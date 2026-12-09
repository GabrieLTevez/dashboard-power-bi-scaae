# Medidas DAX — Dashboard de Gestão de Eventos (SCAAE)

Cole cada medida em **Nova medida** no Power BI Desktop. Confira o valor esperado depois de criar cada uma.

## Medidas base

```dax
Total Eventos =
COUNTROWS ( eventos )
-- Esperado: 24
```

```dax
Total Inscritos =
SUM ( eventos[inscritos] )
-- Esperado: 3.956
```

```dax
Total Presentes =
SUM ( eventos[presentes] )
-- Esperado: 3.441
```

```dax
Total Vagas =
SUM ( eventos[vagas] )
-- Esperado: 4.120
```

## Medidas calculadas

```dax
Taxa de Presença =
DIVIDE ( [Total Presentes], [Total Inscritos] )
-- Esperado: 87,0% — formate como Porcentagem, 1 casa decimal.
-- DIVIDE evita erro de divisão por zero.
```

```dax
Taxa de Ocupação =
DIVIDE ( [Total Inscritos], [Total Vagas] )
-- Esperado: 96,0% — formate como Porcentagem, 1 casa decimal.
```

```dax
Média de Inscritos por Evento =
DIVIDE ( [Total Inscritos], [Total Eventos] )
-- Esperado: 164,8
```

```dax
Inscritos por Canal =
SUM ( InscricoesPorCanal[inscritos] )
-- Use no gráfico de barras por canal.
```

## Por que DIVIDE e não "/"?

`[Total Presentes] / [Total Inscritos]` dá erro se o denominador for zero ou vazio. `DIVIDE` devolve em branco nesses casos, e o visual não mostra erro. É o padrão esperado em projetos de BI.
