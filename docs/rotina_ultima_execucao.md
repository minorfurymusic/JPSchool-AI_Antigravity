# Rotina diária — rodada de 02/12/2026 20:43 (horário de Brasília)

Etapas com erro: 0. Saída literal de cada etapa abaixo.

## 1 documentos dos FIIs (FNET) — OK (247s)

```
período 28/11/2026 a 02/12/2026: 689 documentos listados, 689 novos; resultado: {'texto': 310, 'lido': 226}
fnet_documentos_2026-11.csv: 1584 -> 1584 linhas
fnet_documentos_2026-12.csv: 45 -> 213 linhas
fnet_rendimentos_2026.csv: 361 -> 378 linhas
textos de PDF guardados: 310 documentos
```

## 2 rendimentos novos na base de preços — OK (0s)

```
planilhas/rendimentos.csv: +8 avisos novos do FNET (data conhecida = dia da entrega; depois das 18h, pregão seguinte)
```

## 3 preços dos FIIs (B3) — OK (4s)

```
tabela ia até 30/11/2026; arquivos da B3 baixados: 1; sem arquivo (feriado ou ainda não publicado): 02/12 (404)
planilhas/tecnico/b3_cotahist_fii_diario.csv: 2251 -> 2530 linhas; ia até 30/11/2026; pregões acrescentados: 01/12; 279 códigos
acrescentados em planilhas/precos_2026.csv: 253 linhas, 1 pregões (01/12), 253 fundos; com negócio: 219
valor patrimonial novo da CVM aplicado: 0 linhas
códigos negociados que não estão na tabela (não acrescentados): ['AFHF11', 'APTO11', 'ARXD11', 'BSLT11', 'BTCI11', 'BTHF11', 'BTHI11', 'CPSH11', 'CXTL11', 'DAMT11', 'DAYM11', 'EDGA11', 'FAMB11', 'FYTO11', 'GSRF11', 'GZIT11', 'HCTR11', 'HUSC11', 'IBCR11', 'INHF11', 'JCCJ11', 'KNUQ11', 'MAGM11', 'MCLO11', 'MCRE11', 'ONDA11', 'PCIP11', 'PLAG11', 'PMLL11', 'PMRL11', 'PQDP11', 'PSEC11', 'RBIC11', 'RBRY11', 'RECD11', 'RSRV11', 'RTEL16', 'RZLC11', 'RZZR11', 'SEQR11', 'SMRE11', 'SNEL11', 'SPTW11', 'TRUE11', 'TRXF11', 'TVRI11', 'VIML11', 'VTOT11', 'VVCO11', 'VVMR11', 'XLPR11', 'XPML11', 'ZAGH11']
variação de mais de 25% no fechamento (conferir): []
```

## 4 mercado de fundos e CDI — OK (2s)

```
mercado.csv: +1 dias       data  selic_ano (%)  selic_liquida_ano (%)  indice_mercado  fundos_negociados  mediana_preco_sobre_valor_patrimonial
01/12/2026          13.75                11.3438          1.6344                219                                 0.7989
cdi.csv: +1 dias       data  cdi_ao_dia (%)  cdi_ao_ano (%)  indice_100_do_cdi  indice_105_do_cdi
01/12/2026        0.050788           13.65           2.416841           2.525843
```

## 5 dólar, IFIX e Ibovespa — OK (6s)

```
indicadores_diarios.csv: 2487 -> 2488 linhas (dólar: Banco Central; IFIX e Ibovespa: B3, desde 2017); dias sem valor: {'dolar_ptax_venda (R$)': 0, 'ifix (pontos)': 25, 'ibovespa (pontos)': 25}
últimos dias:
      data  dolar_ptax_venda (R$)  ifix (pontos)  ibovespa (pontos)
30/11/2026                 5.5501        3691.10          178348.24
01/12/2026                 5.5686        3615.97          174631.18
02/12/2026                 5.5912        3617.73          172625.31
```

## 6 IPCA e IGP-M — OK (2s)

```
indicadores_mensais.csv: 119 meses, último 11/2026
    mes  ipca_mes (%)  igpm_mes (%)  ipca_12_meses (%)  igpm_12_meses (%)
10/2026          0.14          1.47               4.63               5.25
11/2026           NaN          1.24                NaN               6.26
```

## 7 Boletim Focus — OK (1s)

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
titulos_publicos_anbima.csv: 550 -> 650 linhas
arquivos da ANBIMA lidos: 2; sem arquivo: nenhum
juro_real_10_anos.csv: 2465 -> 2467 linhas
NTN-B (juro real, IPCA+) em 02/12/2026:
      data titulo vencimento  taxa_indicativa (% ao ano)     pu (R$)
02/12/2026  NTN-B 15/05/2027                      3.5193 4848.187238
02/12/2026  NTN-B 15/08/2028                      7.0787 4789.034837
02/12/2026  NTN-B 15/05/2029                      7.2209 4678.323730
02/12/2026  NTN-B 15/08/2030                      7.3605 4673.274018
02/12/2026  NTN-B 15/05/2031                      7.3776 4568.497278
02/12/2026  NTN-B 15/08/2032                      7.4257 4571.098645
02/12/2026  NTN-B 15/05/2033                      7.4115 4474.451177
02/12/2026  NTN-B 15/05/2035                      7.3945 4407.298616
02/12/2026  NTN-B 15/05/2037                      7.2634 4385.512170
02/12/2026  NTN-B 15/08/2040                      7.1662 4411.478018
02/12/2026  NTN-B 15/05/2045                      7.1407 4273.428651
02/12/2026  NTN-B 15/08/2050                      7.1450 4278.803533
02/12/2026  NTN-B 15/05/2055                      7.1295 4177.268939
02/12/2026  NTN-B 15/08/2060                      7.1591 4199.834839
```
