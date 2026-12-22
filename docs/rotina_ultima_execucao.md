# Rotina diária — rodada de 22/12/2026 05:21 (horário de Brasília)

Etapas com erro: 0. Saída literal de cada etapa abaixo.

## 1 documentos dos FIIs (FNET) — OK (179s)

```
período 15/12/2026 a 22/12/2026: 1102 documentos listados, 1102 novos; resultado: {'lido': 61, 'texto': 226}
fnet_documentos_2026-12.csv: 3153 -> 3260 linhas
fnet_rendimentos_2026.csv: 643 -> 650 linhas
textos de PDF guardados: 226 documentos
```

## 2 rendimentos novos na base de preços — OK (0s)

```
planilhas/rendimentos.csv: +5 avisos novos do FNET (data conhecida = dia da entrega; depois das 18h, pregão seguinte)
```

## 3 preços dos FIIs (B3) — OK (2s)

```
tabela ia até 18/12/2026; arquivos da B3 baixados: 1; sem arquivo (feriado ou ainda não publicado): 22/12 (404)
planilhas/tecnico/b3_cotahist_fii_diario.csv: 6152 -> 6435 linhas; ia até 18/12/2026; pregões acrescentados: 21/12; 283 códigos
acrescentados em planilhas/precos_2026.csv: 253 linhas, 1 pregões (21/12), 253 fundos; com negócio: 219
valor patrimonial novo da CVM aplicado: 0 linhas
códigos negociados que não estão na tabela (não acrescentados): ['AFHF11', 'APTO11', 'ARXD11', 'BINR11', 'BTCI11', 'BTHF11', 'BTHI11', 'CPHG11', 'CPSH11', 'CXTL11', 'DAMT11', 'DAYM11', 'EDGA11', 'FAMB11', 'FYTO11', 'GARE12', 'GATT11', 'GSRF11', 'GZIT11', 'HCTR11', 'HUSC11', 'IBCR11', 'INHF11', 'JCCJ11', 'KNUQ11', 'LASC11', 'LMAI11', 'LRDI11', 'LSII11', 'MAGM11', 'MCLO11', 'MCRE11', 'ONDA11', 'PCIP11', 'PLAG11', 'PMLL11', 'PMRL11', 'PQDP11', 'PSEC11', 'RBIC11', 'RBRY11', 'RSRV11', 'RTEL16', 'RZLC11', 'RZZR11', 'SMRE11', 'SNEL11', 'SPTW11', 'STAY11', 'TRUE11', 'TRXF11', 'TVRI11', 'VCTH11', 'VIML11', 'VTOT11', 'XLPR11', 'XPML11', 'ZAGH11']
variação de mais de 25% no fechamento (conferir): []
```

## 4 mercado de fundos e CDI — OK (1s)

```
mercado.csv: +1 dias       data  selic_ano (%)  selic_liquida_ano (%)  indice_mercado  fundos_negociados  mediana_preco_sobre_valor_patrimonial
21/12/2026          13.75                11.3438          1.6238                219                                 0.7593
cdi.csv: +1 dias       data  cdi_ao_dia (%)  cdi_ao_ano (%)  indice_100_do_cdi  indice_105_do_cdi
18/12/2026        0.050788           13.65           2.432847           2.543409
```

## 5 dólar, IFIX e Ibovespa — OK (5s)

```
indicadores_diarios.csv: 2500 -> 2501 linhas (dólar: Banco Central; IFIX e Ibovespa: B3, desde 2017); dias sem valor: {'dolar_ptax_venda (R$)': 0, 'ifix (pontos)': 25, 'ibovespa (pontos)': 25}
últimos dias:
      data  dolar_ptax_venda (R$)  ifix (pontos)  ibovespa (pontos)
17/12/2026                 5.7256        3425.42          165026.19
18/12/2026                 5.6807        3468.77          165061.41
21/12/2026                 5.6759        3548.22          167388.40
```

## 6 IPCA e IGP-M — OK (1s)

```
indicadores_mensais.csv: 119 meses, último 11/2026
    mes  ipca_mes (%)  igpm_mes (%)  ipca_12_meses (%)  igpm_12_meses (%)
10/2026          0.14          1.47               4.63               5.25
11/2026          0.36          1.24               4.82               6.26
```

## 7 Boletim Focus — OK (1s)

```
focus.csv: 14831 -> 14856 linhas (desde 01/12/2026)
      data indicador  ano_referencia  mediana
17/12/2026     Selic            2027  13.0000
18/12/2026    Câmbio            2026   5.6800
18/12/2026    Câmbio            2027   5.5500
18/12/2026      IPCA            2026   5.2028
18/12/2026      IPCA            2027   5.3765
18/12/2026     Selic            2027  12.7500
```

## 8 juros dos títulos públicos (ANBIMA) — OK (0s)

```
titulos_publicos_anbima.csv: 1250 -> 1300 linhas
arquivos da ANBIMA lidos: 1; sem arquivo: 22/12 (404)
juro_real_10_anos.csv: 2479 -> 2480 linhas
NTN-B (juro real, IPCA+) em 21/12/2026:
      data titulo vencimento  taxa_indicativa (% ao ano)     pu (R$)
21/12/2026  NTN-B 15/05/2027                      2.8000 4885.804624
21/12/2026  NTN-B 15/08/2028                      6.7966 4841.247483
21/12/2026  NTN-B 15/05/2029                      6.9613 4735.832044
21/12/2026  NTN-B 15/08/2030                      7.1600 4734.018672
21/12/2026  NTN-B 15/05/2031                      7.2429 4622.400348
21/12/2026  NTN-B 15/08/2032                      7.3975 4608.469046
21/12/2026  NTN-B 15/05/2033                      7.4004 4507.879671
21/12/2026  NTN-B 15/05/2035                      7.3916 4438.539780
21/12/2026  NTN-B 15/05/2037                      7.3406 4391.219406
21/12/2026  NTN-B 15/08/2040                      7.2600 4406.455568
21/12/2026  NTN-B 15/05/2045                      7.2200 4268.015650
21/12/2026  NTN-B 15/08/2050                      7.2168 4273.561306
21/12/2026  NTN-B 15/05/2055                      7.1800 4180.043122
21/12/2026  NTN-B 15/08/2060                      7.2100 4201.813180
```
