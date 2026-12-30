# Rotina diária — rodada de 30/12/2026 05:55 (horário de Brasília)

Etapas com erro: 0. Saída literal de cada etapa abaixo.

## 1 documentos dos FIIs (FNET) — OK (77s)

```
período 25/12/2026 a 30/12/2026: 221 documentos listados, 221 novos; resultado: {'texto': 100, 'lido': 8}
fnet_documentos_2026-12.csv: 3583 -> 3700 linhas
fnet_rendimentos_2026.csv: 657 -> 665 linhas
textos de PDF guardados: 100 documentos
```

## 2 rendimentos novos na base de preços — OK (0s)

```
planilhas/rendimentos.csv: +4 avisos novos do FNET (data conhecida = dia da entrega; depois das 18h, pregão seguinte)
```

## 3 preços dos FIIs (B3) — OK (3s)

```
tabela ia até 28/12/2026; arquivos da B3 baixados: 1; sem arquivo (feriado ou ainda não publicado): 30/12 (404)
planilhas/tecnico/b3_cotahist_fii_diario.csv: 7283 -> 7567 linhas; ia até 28/12/2026; pregões acrescentados: 29/12; 284 códigos
acrescentados em planilhas/precos_2026.csv: 253 linhas, 1 pregões (29/12), 253 fundos; com negócio: 217
valor patrimonial novo da CVM aplicado: 0 linhas
códigos negociados que não estão na tabela (não acrescentados): ['AFHF11', 'APTO11', 'ARXD11', 'BFCC11', 'BGRB11', 'BSLT11', 'BTCI11', 'BTHF11', 'BTHI11', 'CPSH11', 'CXTL11', 'DAMT11', 'DAYM11', 'EDGA11', 'FYTO11', 'GARE12', 'GATT11', 'GSRF11', 'GZIT11', 'HCTR11', 'IBCR11', 'INHF11', 'IVCI11', 'JCCJ11', 'KNUQ11', 'LASC11', 'LMAI11', 'MAGM11', 'MCLO11', 'MCRE11', 'ONDA11', 'PCIP11', 'PLAG11', 'PMLL11', 'PMRL11', 'PQDP11', 'PSEC11', 'RBIC11', 'RBRY11', 'RECD11', 'RSRV11', 'RTEL16', 'RZLC11', 'RZZR11', 'SMRE11', 'SNEL11', 'SPTW11', 'STAY11', 'TRUE11', 'TRXF11', 'TVRI11', 'VIML11', 'VTOT11', 'VVMR11', 'XLPR11', 'XPML11', 'ZAGH11']
variação de mais de 25% no fechamento (conferir): []
```

## 4 mercado de fundos e CDI — OK (2s)

```
mercado.csv: +1 dias       data  selic_ano (%)  selic_liquida_ano (%)  indice_mercado  fundos_negociados  mediana_preco_sobre_valor_patrimonial
29/12/2026          13.75                11.3438          1.6494                217                                  0.774
cdi.csv: +1 dias       data  cdi_ao_dia (%)  cdi_ao_ano (%)  indice_100_do_cdi  indice_105_do_cdi
28/12/2026        0.050788           13.65           2.439031           2.550198
```

## 5 dólar, IFIX e Ibovespa — OK (7s)

```
indicadores_diarios.csv: 2505 -> 2506 linhas (dólar: Banco Central; IFIX e Ibovespa: B3, desde 2017); dias sem valor: {'dolar_ptax_venda (R$)': 0, 'ifix (pontos)': 26, 'ibovespa (pontos)': 26}
últimos dias:
      data  dolar_ptax_venda (R$)  ifix (pontos)  ibovespa (pontos)
24/12/2026                 5.6779            NaN                NaN
28/12/2026                 5.6691        3607.95          166996.88
29/12/2026                 5.6797        3639.01          168224.93
```

## 6 IPCA e IGP-M — OK (2s)

```
indicadores_mensais.csv: 120 meses, último 12/2026
    mes  ipca_mes (%)  igpm_mes (%)  ipca_12_meses (%)  igpm_12_meses (%)
11/2026          0.36          1.24               4.82               6.26
12/2026           NaN          0.43                NaN               6.73
```

## 7 Boletim Focus — OK (1s)

```
focus.csv: 14876 -> 14876 linhas (desde 14/12/2026)
      data indicador  ano_referencia  mediana
23/12/2026     Selic            2027  12.7500
24/12/2026    Câmbio            2026   5.6750
24/12/2026    Câmbio            2027   5.5500
24/12/2026      IPCA            2026   5.2133
24/12/2026      IPCA            2027   5.3818
24/12/2026     Selic            2027  12.7500
```

## 8 juros dos títulos públicos (ANBIMA) — OK (0s)

```
titulos_publicos_anbima.csv: 1500 -> 1550 linhas
arquivos da ANBIMA lidos: 1; sem arquivo: 30/12 (404)
juro_real_10_anos.csv: 2484 -> 2485 linhas
NTN-B (juro real, IPCA+) em 29/12/2026:
      data titulo vencimento  taxa_indicativa (% ao ano)     pu (R$)
29/12/2026  NTN-B 15/05/2027                      2.5411 4900.891365
29/12/2026  NTN-B 15/08/2028                      6.6736 4863.922181
29/12/2026  NTN-B 15/05/2029                      6.8740 4758.324086
29/12/2026  NTN-B 15/08/2030                      7.0505 4763.720030
29/12/2026  NTN-B 15/05/2031                      7.1600 4650.016006
29/12/2026  NTN-B 15/08/2032                      7.3284 4636.389205
29/12/2026  NTN-B 15/05/2033                      7.3592 4530.670986
29/12/2026  NTN-B 15/05/2035                      7.3870 4453.167356
29/12/2026  NTN-B 15/05/2037                      7.3868 4389.939193
29/12/2026  NTN-B 15/08/2040                      7.3297 4393.835997
29/12/2026  NTN-B 15/05/2045                      7.2800 4254.939689
29/12/2026  NTN-B 15/08/2050                      7.2511 4270.056020
29/12/2026  NTN-B 15/05/2055                      7.2015 4181.659598
29/12/2026  NTN-B 15/08/2060                      7.2240 4207.068104
```
