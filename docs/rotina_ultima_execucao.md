# Rotina diária — rodada de 11/12/2026 14:30 (horário de Brasília)

Etapas com erro: 0. Saída literal de cada etapa abaixo.

## 1 documentos dos FIIs (FNET) — OK (213s)

```
período 07/12/2026 a 11/12/2026: 713 documentos listados, 713 novos; resultado: {'lido': 83, 'texto': 242, 'sem_texto': 13}
fnet_documentos_2026-12.csv: 1013 -> 1146 linhas
fnet_rendimentos_2026.csv: 503 -> 512 linhas
textos de PDF guardados: 242 documentos
pendências (PDF só imagem ou erro): 13 — ids 1403602, 1403604, 1403606, 1403608, 1403610, 1403612, 1403615, 1403620, 1403621, 1403625, 1403631, 1403635, 1403637
```

## 2 rendimentos novos na base de preços — OK (0s)

```
planilhas/rendimentos.csv: +7 avisos novos do FNET (data conhecida = dia da entrega; depois das 18h, pregão seguinte)
```

## 3 preços dos FIIs (B3) — OK (4s)

```
tabela ia até 09/12/2026; arquivos da B3 baixados: 1; sem arquivo (feriado ou ainda não publicado): 11/12 (404)
planilhas/tecnico/b3_cotahist_fii_diario.csv: 4215 -> 4494 linhas; ia até 09/12/2026; pregões acrescentados: 10/12; 279 códigos
acrescentados em planilhas/precos_2026.csv: 253 linhas, 1 pregões (10/12), 253 fundos; com negócio: 221
valor patrimonial novo da CVM aplicado: 0 linhas
códigos negociados que não estão na tabela (não acrescentados): ['AFHF11', 'APTO11', 'ARXD11', 'BSLT11', 'BTCI11', 'BTHF11', 'BTHI11', 'CPSH11', 'CXTL11', 'DAYM11', 'EDGA11', 'FYTO11', 'GATT11', 'GSRF11', 'GZIT11', 'HCTR11', 'HUSC11', 'IBCR11', 'INHF11', 'JCCJ11', 'KNUQ11', 'LASC11', 'LMAI11', 'MAGM11', 'MCLO11', 'MCRE11', 'ONDA11', 'PCIP11', 'PLAG11', 'PMLL11', 'PMRL11', 'PQDP11', 'PSEC11', 'RBIC11', 'RBRY11', 'RECD11', 'RRES11', 'RSRV11', 'RTEL16', 'RZLC11', 'RZZR11', 'SEQR11', 'SMRE11', 'SNEL11', 'SPTW11', 'TRPL11', 'TRUE11', 'TRXF11', 'TVRI11', 'VIML11', 'VTOT11', 'VVMR11', 'XLPR11', 'XPML11', 'ZAGH11']
variação de mais de 25% no fechamento (conferir): []
```

## 4 mercado de fundos e CDI — OK (3s)

```
mercado.csv: +1 dias       data  selic_ano (%)  selic_liquida_ano (%)  indice_mercado  fundos_negociados  mediana_preco_sobre_valor_patrimonial
10/12/2026          13.75                11.3438          1.6114                221                                 0.7687
cdi.csv: +1 dias       data  cdi_ao_dia (%)  cdi_ao_ano (%)  indice_100_do_cdi  indice_105_do_cdi
10/12/2026        0.050788           13.65           2.425447           2.535287
```

## 5 dólar, IFIX e Ibovespa — OK (8s)

```
indicadores_diarios.csv: 2494 -> 2495 linhas (dólar: Banco Central; IFIX e Ibovespa: B3, desde 2017); dias sem valor: {'dolar_ptax_venda (R$)': 0, 'ifix (pontos)': 26, 'ibovespa (pontos)': 26}
últimos dias:
      data  dolar_ptax_venda (R$)  ifix (pontos)  ibovespa (pontos)
09/12/2026                 5.6853        3544.28          168112.33
10/12/2026                 5.7344        3514.70          165566.43
11/12/2026                 5.7407            NaN                NaN
```

## 6 IPCA e IGP-M — OK (2s)

```
indicadores_mensais.csv: 119 meses, último 11/2026
    mes  ipca_mes (%)  igpm_mes (%)  ipca_12_meses (%)  igpm_12_meses (%)
10/2026          0.14          1.47               4.63               5.25
11/2026          0.36          1.24               4.82               6.26
```

## 7 Boletim Focus — OK (0s)

```
focus.csv: 14803 -> 14803 linhas (desde 24/11/2026)
      data indicador  ano_referencia  mediana
04/12/2026    Câmbio            2026   5.6000
04/12/2026    Câmbio            2027   5.5000
04/12/2026      IPCA            2026   5.1822
04/12/2026      IPCA            2027   5.3160
04/12/2026     Selic            2026  13.7500
04/12/2026     Selic            2027  13.0000
```

## 8 juros dos títulos públicos (ANBIMA) — OK (0s)

```
titulos_publicos_anbima.csv: 900 -> 950 linhas
arquivos da ANBIMA lidos: 1; sem arquivo: 11/12 (404)
juro_real_10_anos.csv: 2472 -> 2473 linhas
NTN-B (juro real, IPCA+) em 10/12/2026:
      data titulo vencimento  taxa_indicativa (% ao ano)     pu (R$)
10/12/2026  NTN-B 15/05/2027                      3.1440 4864.547810
10/12/2026  NTN-B 15/08/2028                      7.0200 4805.899987
10/12/2026  NTN-B 15/05/2029                      7.1700 4695.913778
10/12/2026  NTN-B 15/08/2030                      7.3957 4680.945467
10/12/2026  NTN-B 15/05/2031                      7.4811 4563.764704
10/12/2026  NTN-B 15/08/2032                      7.5461 4559.236395
10/12/2026  NTN-B 15/05/2033                      7.5500 4455.884685
10/12/2026  NTN-B 15/05/2035                      7.5040 4389.697658
10/12/2026  NTN-B 15/05/2037                      7.4056 4352.681366
10/12/2026  NTN-B 15/08/2040                      7.2856 4378.788550
10/12/2026  NTN-B 15/05/2045                      7.2475 4238.626380
10/12/2026  NTN-B 15/08/2050                      7.2641 4233.662473
10/12/2026  NTN-B 15/05/2055                      7.2400 4132.905206
10/12/2026  NTN-B 15/08/2060                      7.2628 4157.337012
```
