# Rotina diária — rodada de 05/12/2026 07:03 (horário de Brasília)

Etapas com erro: 0. Saída literal de cada etapa abaixo.

## 1 documentos dos FIIs (FNET) — OK (282s)

```
período 30/11/2026 a 05/12/2026: 908 documentos listados, 908 novos; resultado: {'texto': 379, 'lido': 245, 'sem_texto': 26}
fnet_documentos_2026-11.csv: 1584 -> 1584 linhas
fnet_documentos_2026-12.csv: 284 -> 433 linhas
fnet_rendimentos_2026.csv: 383 -> 400 linhas
textos de PDF guardados: 379 documentos
pendências (PDF só imagem ou erro): 26 — ids 1402617, 1402618, 1402620, 1402621, 1402622, 1402624, 1402626, 1402627, 1402629, 1402631, 1402632, 1402634, 1402635, 1402636, 1402639, 1402641, 1402643, 1402646, 1402647, 1402651
```

## 2 rendimentos novos na base de preços — OK (0s)

```
planilhas/rendimentos.csv: +12 avisos novos do FNET (data conhecida = dia da entrega; depois das 18h, pregão seguinte)
```

## 3 preços dos FIIs (B3) — OK (3s)

```
tabela ia até 03/12/2026; arquivos da B3 baixados: 1; sem arquivo (feriado ou ainda não publicado): nenhum
planilhas/tecnico/b3_cotahist_fii_diario.csv: 3090 -> 3369 linhas; ia até 03/12/2026; pregões acrescentados: 04/12; 279 códigos
acrescentados em planilhas/precos_2026.csv: 253 linhas, 1 pregões (04/12), 253 fundos; com negócio: 219
valor patrimonial novo da CVM aplicado: 0 linhas
códigos negociados que não estão na tabela (não acrescentados): ['AFHF11', 'APTO11', 'ARXD11', 'BSLT11', 'BTCI11', 'BTHF11', 'BTHI11', 'CPSH11', 'DAMT11', 'DAYM11', 'EDGA11', 'FAMB11', 'FYTO11', 'GSRF11', 'GZIT11', 'HCTR11', 'HUSC11', 'IBCR11', 'INHF11', 'JCCJ11', 'KNUQ11', 'LASC11', 'LMAI11', 'LRDI11', 'MAGM11', 'MCLO11', 'MCRE11', 'ONDA11', 'PCIP11', 'PLAG11', 'PMLL11', 'PMRL11', 'PQDP11', 'PSEC11', 'RBIC11', 'RBRY11', 'RECD11', 'RSRV11', 'RZZR11', 'SEQR11', 'SMRE11', 'SNEL11', 'SPTW11', 'TRPL11', 'TRUE11', 'TRXF11', 'TVRI11', 'VCTH11', 'VIML11', 'VTOT11', 'VVMR11', 'XLPR11', 'XPML11', 'ZAGH11']
variação de mais de 25% no fechamento (conferir): [('BRIP11', datetime.date(2026, 12, 4), np.float64(449.0), np.float64(600.0)), ('KNRE11', datetime.date(2026, 12, 4), np.float64(0.17), np.float64(0.22))]
```

## 4 mercado de fundos e CDI — OK (2s)

```
mercado.csv: +1 dias       data  selic_ano (%)  selic_liquida_ano (%)  indice_mercado  fundos_negociados  mediana_preco_sobre_valor_patrimonial
04/12/2026          13.75                11.3438          1.6265                219                                 0.7876
cdi.csv: +1 dias       data  cdi_ao_dia (%)  cdi_ao_ano (%)  indice_100_do_cdi  indice_105_do_cdi
03/12/2026        0.050788           13.65           2.419297           2.528537
```

## 5 dólar, IFIX e Ibovespa — OK (5s)

```
indicadores_diarios.csv: 2489 -> 2490 linhas (dólar: Banco Central; IFIX e Ibovespa: B3, desde 2017); dias sem valor: {'dolar_ptax_venda (R$)': 0, 'ifix (pontos)': 25, 'ibovespa (pontos)': 25}
últimos dias:
      data  dolar_ptax_venda (R$)  ifix (pontos)  ibovespa (pontos)
02/12/2026                 5.5912        3617.73          172625.31
03/12/2026                 5.6065        3583.26          170703.08
04/12/2026                 5.6934        3591.30          170284.48
```

## 6 IPCA e IGP-M — OK (1s)

```
indicadores_mensais.csv: 119 meses, último 11/2026
    mes  ipca_mes (%)  igpm_mes (%)  ipca_12_meses (%)  igpm_12_meses (%)
10/2026          0.14          1.47               4.63               5.25
11/2026           NaN          1.24                NaN               6.26
```

## 7 Boletim Focus — OK (0s)

```
focus.csv: 14773 -> 14773 linhas (desde 17/11/2026)
      data indicador  ano_referencia  mediana
27/11/2026    Câmbio            2026   5.6000
27/11/2026    Câmbio            2027   5.5000
27/11/2026      IPCA            2026   5.1715
27/11/2026      IPCA            2027   5.1885
27/11/2026     Selic            2026  13.7500
27/11/2026     Selic            2027  13.0000
```

## 8 juros dos títulos públicos (ANBIMA) — OK (0s)

```
titulos_publicos_anbima.csv: 700 -> 750 linhas
arquivos da ANBIMA lidos: 1; sem arquivo: nenhum
juro_real_10_anos.csv: 2468 -> 2469 linhas
NTN-B (juro real, IPCA+) em 04/12/2026:
      data titulo vencimento  taxa_indicativa (% ao ano)     pu (R$)
04/12/2026  NTN-B 15/05/2027                      3.3335 4854.970635
04/12/2026  NTN-B 15/08/2028                      7.0985 4791.842159
04/12/2026  NTN-B 15/05/2029                      7.2200 4682.595501
04/12/2026  NTN-B 15/08/2030                      7.3900 4673.286718
04/12/2026  NTN-B 15/05/2031                      7.4480 4560.930755
04/12/2026  NTN-B 15/08/2032                      7.5264 4554.860433
04/12/2026  NTN-B 15/05/2033                      7.5159 4455.271758
04/12/2026  NTN-B 15/05/2035                      7.5252 4375.984458
04/12/2026  NTN-B 15/05/2037                      7.3883 4350.196353
04/12/2026  NTN-B 15/08/2040                      7.3172 4359.275527
04/12/2026  NTN-B 15/05/2045                      7.2783 4217.864296
04/12/2026  NTN-B 15/08/2050                      7.2857 4215.960444
04/12/2026  NTN-B 15/05/2055                      7.2669 4112.205299
04/12/2026  NTN-B 15/08/2060                      7.2892 4136.419616
```
