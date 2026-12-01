# Rotina diária — rodada de 01/12/2026 15:28 (horário de Brasília)

Etapas com erro: 0. Saída literal de cada etapa abaixo.

## 1 documentos dos FIIs (FNET) — OK (620s)

```
período 24/11/2026 a 01/12/2026: 914 documentos listados, 914 novos; resultado: {'texto': 409, 'lido': 226}
fnet_documentos_2026-11.csv: 1108 -> 1584 linhas
fnet_documentos_2026-12.csv: 0 -> 45 linhas
fnet_rendimentos_2026.csv: 107 -> 361 linhas
textos de PDF guardados: 409 documentos
```

## 2 rendimentos novos na base de preços — OK (0s)

```
planilhas/rendimentos.csv: +228 avisos novos do FNET (data conhecida = dia da entrega; depois das 18h, pregão seguinte)
```

## 3 preços dos FIIs (B3) — OK (4s)

```
tabela ia até 27/11/2026; arquivos da B3 baixados: 1; sem arquivo (feriado ou ainda não publicado): 01/12 (404)
planilhas/tecnico/b3_cotahist_fii_diario.csv: 1956 -> 2251 linhas; ia até 27/11/2026; pregões acrescentados: 30/11; 295 códigos
acrescentados em planilhas/precos_2026.csv: 253 linhas, 1 pregões (30/11), 253 fundos; com negócio: 228
valor patrimonial novo da CVM aplicado: 0 linhas
códigos negociados que não estão na tabela (não acrescentados): ['AFHF11', 'APTO11', 'ARXD11', 'BGRB11', 'BSLT11', 'BTCI11', 'BTHF11', 'BTHI11', 'CENU11', 'CPSH11', 'CXTL11', 'DAMT11', 'DAYM11', 'EDGA11', 'FYTO11', 'GSRF11', 'GZIT11', 'HCTR11', 'HUSC11', 'IBCR11', 'INHF11', 'JCCJ11', 'KNUQ11', 'LASC11', 'LMAI11', 'MAGM11', 'MCLO11', 'MCRE11', 'ONDA11', 'PCIP11', 'PLAG11', 'PMLL11', 'PMRL11', 'PQDP11', 'PSEC11', 'RBIC11', 'RBRY11', 'RECD11', 'RJDA15', 'RSRV11', 'RTEL16', 'RZLC11', 'RZZR11', 'SEQR11', 'SMRE11', 'SNEL11', 'SPG215', 'SPTW11', 'TRPL11', 'TRUE11', 'TRXF11', 'TVRI11', 'VIML11', 'VTOT11', 'VVCO11', 'VVMR11', 'XLPR11', 'XPML11', 'ZAGH11']
variação de mais de 25% no fechamento (conferir): [('CARE11', datetime.date(2026, 11, 30), np.float64(4.25), np.float64(5.5))]
```

## 4 mercado de fundos e CDI — OK (2s)

```
mercado.csv: +1 dias       data  selic_ano (%)  selic_liquida_ano (%)  indice_mercado  fundos_negociados  mediana_preco_sobre_valor_patrimonial
30/11/2026          13.75                11.3438          1.6667                228                                 0.8074
cdi.csv: +2 dias       data  cdi_ao_dia (%)  cdi_ao_ano (%)  indice_100_do_cdi  indice_105_do_cdi
27/11/2026        0.050788           13.65           2.414388           2.523151
30/11/2026        0.050788           13.65           2.415614           2.524497
```

## 5 dólar, IFIX e Ibovespa — OK (8s)

```
indicadores_diarios.csv: 2485 -> 2487 linhas (dólar: Banco Central; IFIX e Ibovespa: B3, desde 2017); dias sem valor: {'dolar_ptax_venda (R$)': 0, 'ifix (pontos)': 26, 'ibovespa (pontos)': 26}
últimos dias:
      data  dolar_ptax_venda (R$)  ifix (pontos)  ibovespa (pontos)
27/11/2026                 5.5430        3664.06          176573.35
30/11/2026                 5.5501        3691.10          178348.24
01/12/2026                 5.5686            NaN                NaN
```

## 6 IPCA e IGP-M — OK (4s)

```
indicadores_mensais.csv: 119 meses, último 11/2026
    mes  ipca_mes (%)  igpm_mes (%)  ipca_12_meses (%)  igpm_12_meses (%)
10/2026          0.14          1.47               4.63               5.25
11/2026           NaN          1.24                NaN               6.26
```

## 7 Boletim Focus — OK (1s)

```
focus.csv: 14743 -> 14773 linhas (desde 09/11/2026)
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
titulos_publicos_anbima.csv: 500 -> 550 linhas
arquivos da ANBIMA lidos: 1; sem arquivo: 01/12 (404)
juro_real_10_anos.csv: 2464 -> 2465 linhas
NTN-B (juro real, IPCA+) em 30/11/2026:
      data titulo vencimento  taxa_indicativa (% ao ano)     pu (R$)
30/11/2026  NTN-B 15/05/2027                      3.5036 4845.542847
30/11/2026  NTN-B 15/08/2028                      7.1192 4781.883574
30/11/2026  NTN-B 15/05/2029                      7.2305 4673.193864
30/11/2026  NTN-B 15/08/2030                      7.3777 4666.592268
30/11/2026  NTN-B 15/05/2031                      7.4003 4560.579526
30/11/2026  NTN-B 15/08/2032                      7.4854 4554.828823
30/11/2026  NTN-B 15/05/2033                      7.4650 4458.453169
30/11/2026  NTN-B 15/05/2035                      7.4570 4386.371006
30/11/2026  NTN-B 15/05/2037                      7.3677 4348.769156
30/11/2026  NTN-B 15/08/2040                      7.2680 4369.611269
30/11/2026  NTN-B 15/05/2045                      7.2517 4221.680065
30/11/2026  NTN-B 15/08/2050                      7.2617 4219.643657
30/11/2026  NTN-B 15/05/2055                      7.2431 4116.613823
30/11/2026  NTN-B 15/08/2060                      7.2529 4147.532812
```
