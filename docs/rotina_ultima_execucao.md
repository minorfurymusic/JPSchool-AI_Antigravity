# Rotina diária — rodada de 18/12/2026 04:39 (horário de Brasília)

Etapas com erro: 0. Saída literal de cada etapa abaixo.

## 1 documentos dos FIIs (FNET) — OK (135s)

```
período 13/12/2026 a 18/12/2026: 1464 documentos listados, 1464 novos; resultado: {'lido': 70, 'texto': 160}
fnet_documentos_2026-12.csv: 2900 -> 3006 linhas
fnet_rendimentos_2026.csv: 602 -> 628 linhas
textos de PDF guardados: 160 documentos
```

## 2 rendimentos novos na base de preços — OK (0s)

```
planilhas/rendimentos.csv: +19 avisos novos do FNET (data conhecida = dia da entrega; depois das 18h, pregão seguinte)
```

## 3 preços dos FIIs (B3) — OK (4s)

```
tabela ia até 16/12/2026; arquivos da B3 baixados: 1; sem arquivo (feriado ou ainda não publicado): 18/12 (404)
planilhas/tecnico/b3_cotahist_fii_diario.csv: 5607 -> 5875 linhas; ia até 16/12/2026; pregões acrescentados: 17/12; 268 códigos
acrescentados em planilhas/precos_2026.csv: 253 linhas, 1 pregões (17/12), 253 fundos; com negócio: 218
valor patrimonial novo da CVM aplicado: 0 linhas
códigos negociados que não estão na tabela (não acrescentados): ['AFHF11', 'APTO11', 'ARXD11', 'BSLT11', 'BTCI11', 'BTHF11', 'BTHI11', 'CPSH11', 'CXTL11', 'DAMT11', 'DAYM11', 'EDGA11', 'FYTO11', 'GATT11', 'GSRF11', 'GZIT11', 'HCTR11', 'IBCR11', 'INHF11', 'JCCJ11', 'KNUQ11', 'LASC11', 'LMAI11', 'LSII11', 'MAGM11', 'MCLO11', 'MCRE11', 'ONDA11', 'PCIP11', 'PLAG11', 'PMLL11', 'PMRL11', 'PQDP11', 'PSEC11', 'RBIC11', 'RBRY11', 'RECD11', 'RRES11', 'RZLC11', 'SMRE11', 'SNEL11', 'SPTW11', 'STAY11', 'TRUE11', 'TRXF11', 'TVRI11', 'VCTH11', 'VIML11', 'XPML11', 'ZAGH11']
variação de mais de 25% no fechamento (conferir): []
```

## 4 mercado de fundos e CDI — OK (2s)

```
mercado.csv: +1 dias       data  selic_ano (%)  selic_liquida_ano (%)  indice_mercado  fundos_negociados  mediana_preco_sobre_valor_patrimonial
17/12/2026          13.75                11.3438          1.5983                218                                 0.7486
cdi.csv: +1 dias       data  cdi_ao_dia (%)  cdi_ao_ano (%)  indice_100_do_cdi  indice_105_do_cdi
16/12/2026        0.050788           13.65           2.430378           2.540699
```

## 5 dólar, IFIX e Ibovespa — OK (7s)

```
indicadores_diarios.csv: 2498 -> 2499 linhas (dólar: Banco Central; IFIX e Ibovespa: B3, desde 2017); dias sem valor: {'dolar_ptax_venda (R$)': 0, 'ifix (pontos)': 25, 'ibovespa (pontos)': 25}
últimos dias:
      data  dolar_ptax_venda (R$)  ifix (pontos)  ibovespa (pontos)
15/12/2026                 5.7868        3471.20          162465.66
16/12/2026                 5.7691        3453.31          163610.00
17/12/2026                 5.7256        3425.42          165026.19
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
focus.csv: 14831 -> 14831 linhas (desde 01/12/2026)
      data indicador  ano_referencia  mediana
10/12/2026     Selic            2027  13.0000
11/12/2026    Câmbio            2026   5.6000
11/12/2026    Câmbio            2027   5.5022
11/12/2026      IPCA            2026   5.2000
11/12/2026      IPCA            2027   5.3188
11/12/2026     Selic            2027  13.0000
```

## 8 juros dos títulos públicos (ANBIMA) — OK (0s)

```
titulos_publicos_anbima.csv: 1150 -> 1200 linhas
arquivos da ANBIMA lidos: 1; sem arquivo: 18/12 (404)
juro_real_10_anos.csv: 2477 -> 2478 linhas
NTN-B (juro real, IPCA+) em 17/12/2026:
      data titulo vencimento  taxa_indicativa (% ao ano)     pu (R$)
17/12/2026  NTN-B 15/05/2027                      2.8773 4879.649911
17/12/2026  NTN-B 15/08/2028                      6.8351 4832.417271
17/12/2026  NTN-B 15/05/2029                      6.9981 4726.159410
17/12/2026  NTN-B 15/08/2030                      7.2598 4713.676533
17/12/2026  NTN-B 15/05/2031                      7.3300 4601.925056
17/12/2026  NTN-B 15/08/2032                      7.4524 4591.335702
17/12/2026  NTN-B 15/05/2033                      7.4579 4489.195657
17/12/2026  NTN-B 15/05/2035                      7.4200 4425.050731
17/12/2026  NTN-B 15/05/2037                      7.3217 4391.437083
17/12/2026  NTN-B 15/08/2040                      7.1794 4430.803209
17/12/2026  NTN-B 15/05/2045                      7.1754 4281.794849
17/12/2026  NTN-B 15/08/2050                      7.1849 4283.213793
17/12/2026  NTN-B 15/05/2055                      7.1603 4184.587554
17/12/2026  NTN-B 15/08/2060                      7.1847 4209.543722
```
