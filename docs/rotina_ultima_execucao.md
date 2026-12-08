# Rotina diária — rodada de 08/12/2026 09:43 (horário de Brasília)

Etapas com erro: 0. Saída literal de cada etapa abaixo.

## 1 documentos dos FIIs (FNET) — OK (179s)

```
período 01/12/2026 a 08/12/2026: 668 documentos listados, 668 novos; resultado: {'texto': 234, 'lido': 85, 'sem_texto': 39}
fnet_documentos_2026-12.csv: 433 -> 668 linhas
fnet_rendimentos_2026.csv: 400 -> 461 linhas
textos de PDF guardados: 234 documentos
pendências (PDF só imagem ou erro): 39 — ids 1402617, 1402618, 1402620, 1402621, 1402622, 1402624, 1402626, 1402627, 1402629, 1402631, 1402632, 1402634, 1402635, 1402636, 1402639, 1402641, 1402643, 1402646, 1402647, 1402651
```

## 2 rendimentos novos na base de preços — OK (0s)

```
planilhas/rendimentos.csv: +45 avisos novos do FNET (data conhecida = dia da entrega; depois das 18h, pregão seguinte)
```

## 3 preços dos FIIs (B3) — OK (2s)

```
tabela ia até 04/12/2026; arquivos da B3 baixados: 1; sem arquivo (feriado ou ainda não publicado): 08/12 (404)
planilhas/tecnico/b3_cotahist_fii_diario.csv: 3369 -> 3653 linhas; ia até 04/12/2026; pregões acrescentados: 07/12; 284 códigos
acrescentados em planilhas/precos_2026.csv: 253 linhas, 1 pregões (07/12), 253 fundos; com negócio: 221
valor patrimonial novo da CVM aplicado: 0 linhas
códigos negociados que não estão na tabela (não acrescentados): ['AFHF11', 'APTO11', 'ARXD11', 'BINR11', 'BSLT11', 'BTCI11', 'BTHF11', 'BTHI11', 'BTSI11', 'CPSH11', 'DAMT11', 'DAYM11', 'EDGA11', 'FAMB11', 'FYTO11', 'GSRF11', 'GZIT11', 'HCTR11', 'HUSC11', 'IBCR11', 'INHF11', 'JCCJ11', 'KNUQ11', 'LASC11', 'LMAI11', 'MAGM11', 'MCLO11', 'MCRE11', 'OBAL11', 'ONDA11', 'PCIP11', 'PLAG11', 'PMLL11', 'PMRL11', 'PQDP11', 'PSEC11', 'RBIC11', 'RBRY11', 'RECD11', 'RSRV11', 'RZLC11', 'RZZR11', 'SEQR11', 'SMRE11', 'SNEL11', 'SPTW11', 'TRUE11', 'TRXF11', 'TVRI11', 'VIML11', 'VTOT11', 'VVMR11', 'XLPR11', 'XPML11', 'ZAGH11']
variação de mais de 25% no fechamento (conferir): []
```

## 4 mercado de fundos e CDI — OK (1s)

```
mercado.csv: +1 dias       data  selic_ano (%)  selic_liquida_ano (%)  indice_mercado  fundos_negociados  mediana_preco_sobre_valor_patrimonial
07/12/2026          13.75                11.3438          1.6268                221                                  0.781
cdi.csv: +2 dias       data  cdi_ao_dia (%)  cdi_ao_ano (%)  indice_100_do_cdi  indice_105_do_cdi
04/12/2026        0.050788           13.65           2.420526           2.529886
07/12/2026        0.050788           13.65           2.421755           2.531235
```

## 5 dólar, IFIX e Ibovespa — OK (6s)

```
indicadores_diarios.csv: 2490 -> 2491 linhas (dólar: Banco Central; IFIX e Ibovespa: B3, desde 2017); dias sem valor: {'dolar_ptax_venda (R$)': 0, 'ifix (pontos)': 25, 'ibovespa (pontos)': 25}
últimos dias:
      data  dolar_ptax_venda (R$)  ifix (pontos)  ibovespa (pontos)
03/12/2026                 5.6065        3583.26          170703.08
04/12/2026                 5.6934        3591.30          170284.48
07/12/2026                 5.6706        3584.52          168866.78
```

## 6 IPCA e IGP-M — OK (0s)

```
indicadores_mensais.csv: 119 meses, último 11/2026
    mes  ipca_mes (%)  igpm_mes (%)  ipca_12_meses (%)  igpm_12_meses (%)
10/2026          0.14          1.47               4.63               5.25
11/2026           NaN          1.24                NaN               6.26
```

## 7 Boletim Focus — OK (1s)

```
focus.csv: 14773 -> 14803 linhas (desde 17/11/2026)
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
titulos_publicos_anbima.csv: 750 -> 800 linhas
arquivos da ANBIMA lidos: 1; sem arquivo: 08/12 (404)
juro_real_10_anos.csv: 2469 -> 2470 linhas
NTN-B (juro real, IPCA+) em 07/12/2026:
      data titulo vencimento  taxa_indicativa (% ao ano)     pu (R$)
07/12/2026  NTN-B 15/05/2027                      3.3953 4855.167898
07/12/2026  NTN-B 15/08/2028                      7.0817 4795.162463
07/12/2026  NTN-B 15/05/2029                      7.2231 4684.375837
07/12/2026  NTN-B 15/08/2030                      7.3877 4675.730500
07/12/2026  NTN-B 15/05/2031                      7.4595 4561.102033
07/12/2026  NTN-B 15/08/2032                      7.5300 4556.217202
07/12/2026  NTN-B 15/05/2033                      7.5200 4456.401113
07/12/2026  NTN-B 15/05/2035                      7.5283 4377.152984
07/12/2026  NTN-B 15/05/2037                      7.3885 4352.102078
07/12/2026  NTN-B 15/08/2040                      7.3182 4360.867025
07/12/2026  NTN-B 15/05/2045                      7.2727 4222.149309
07/12/2026  NTN-B 15/08/2050                      7.2800 4220.522627
07/12/2026  NTN-B 15/05/2055                      7.2600 4117.457957
07/12/2026  NTN-B 15/08/2060                      7.2827 4141.585481
```
