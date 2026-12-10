# Rotina diária — rodada de 10/12/2026 13:16 (horário de Brasília)

Etapas com erro: 0. Saída literal de cada etapa abaixo.

## 1 documentos dos FIIs (FNET) — OK (134s)

```
período 06/12/2026 a 10/12/2026: 580 documentos listados, 580 novos; resultado: {'lido': 74, 'texto': 190, 'sem_texto': 13}
fnet_documentos_2026-12.csv: 822 -> 1013 linhas
fnet_rendimentos_2026.csv: 487 -> 503 linhas
textos de PDF guardados: 190 documentos
pendências (PDF só imagem ou erro): 13 — ids 1403602, 1403604, 1403606, 1403608, 1403610, 1403612, 1403615, 1403620, 1403621, 1403625, 1403631, 1403635, 1403637
```

## 2 rendimentos novos na base de preços — OK (0s)

```
planilhas/rendimentos.csv: +6 avisos novos do FNET (data conhecida = dia da entrega; depois das 18h, pregão seguinte)
```

## 3 preços dos FIIs (B3) — OK (3s)

```
tabela ia até 08/12/2026; arquivos da B3 baixados: 1; sem arquivo (feriado ou ainda não publicado): 10/12 (404)
planilhas/tecnico/b3_cotahist_fii_diario.csv: 3936 -> 4215 linhas; ia até 08/12/2026; pregões acrescentados: 09/12; 279 códigos
acrescentados em planilhas/precos_2026.csv: 253 linhas, 1 pregões (09/12), 253 fundos; com negócio: 214
valor patrimonial novo da CVM aplicado: 0 linhas
códigos negociados que não estão na tabela (não acrescentados): ['AFHF11', 'APTO11', 'ARXD11', 'BSLT11', 'BTCI11', 'BTHF11', 'BTHI11', 'CPSH11', 'CXTL11', 'DAMT11', 'DAYM11', 'EDGA11', 'FAMB11', 'FYTO11', 'GATT11', 'GSRF11', 'GZIT11', 'HCTR11', 'HUSC11', 'IBCR11', 'INHF11', 'JCCJ11', 'KNUQ11', 'LASC11', 'LMAI11', 'MAGM11', 'MCLO11', 'MCRE11', 'ONDA11', 'PCIP11', 'PLAG11', 'PMLL11', 'PMRL11', 'PQDP11', 'PSEC11', 'RBIC11', 'RBRY11', 'RECD11', 'RRES11', 'RSRV11', 'RZLC11', 'RZZR11', 'SEQR11', 'SMRE11', 'SNEL11', 'SPG215', 'SPTW11', 'TRUE11', 'TRXF11', 'TVRI11', 'VCTH11', 'VIML11', 'VTOT11', 'VVMR11', 'XLPR11', 'XPML11', 'ZAGH11']
variação de mais de 25% no fechamento (conferir): []
```

## 4 mercado de fundos e CDI — OK (2s)

```
mercado.csv: +1 dias       data  selic_ano (%)  selic_liquida_ano (%)  indice_mercado  fundos_negociados  mediana_preco_sobre_valor_patrimonial
09/12/2026          13.75                11.3438          1.6176                214                                 0.7671
cdi.csv: +1 dias       data  cdi_ao_dia (%)  cdi_ao_ano (%)  indice_100_do_cdi  indice_105_do_cdi
09/12/2026        0.050788           13.65           2.424215           2.533935
```

## 5 dólar, IFIX e Ibovespa — OK (6s)

```
indicadores_diarios.csv: 2492 -> 2494 linhas (dólar: Banco Central; IFIX e Ibovespa: B3, desde 2017); dias sem valor: {'dolar_ptax_venda (R$)': 0, 'ifix (pontos)': 26, 'ibovespa (pontos)': 26}
últimos dias:
      data  dolar_ptax_venda (R$)  ifix (pontos)  ibovespa (pontos)
08/12/2026                 5.7726        3569.49          167726.17
09/12/2026                 5.6853        3544.28          168112.33
10/12/2026                 5.7344            NaN                NaN
```

## 6 IPCA e IGP-M — OK (1s)

```
indicadores_mensais.csv: 119 meses, último 11/2026
    mes  ipca_mes (%)  igpm_mes (%)  ipca_12_meses (%)  igpm_12_meses (%)
10/2026          0.14          1.47               4.63               5.25
11/2026           NaN          1.24                NaN               6.26
```

## 7 Boletim Focus — OK (1s)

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
titulos_publicos_anbima.csv: 850 -> 900 linhas
arquivos da ANBIMA lidos: 1; sem arquivo: 10/12 (404)
juro_real_10_anos.csv: 2471 -> 2472 linhas
NTN-B (juro real, IPCA+) em 09/12/2026:
      data titulo vencimento  taxa_indicativa (% ao ano)     pu (R$)
09/12/2026  NTN-B 15/05/2027                      3.2313 4861.381964
09/12/2026  NTN-B 15/08/2028                      7.0400 4802.366000
09/12/2026  NTN-B 15/05/2029                      7.1802 4692.814836
09/12/2026  NTN-B 15/08/2030                      7.3848 4680.376065
09/12/2026  NTN-B 15/05/2031                      7.4639 4564.526546
09/12/2026  NTN-B 15/08/2032                      7.5200 4562.406356
09/12/2026  NTN-B 15/05/2033                      7.5155 4461.479534
09/12/2026  NTN-B 15/05/2035                      7.5000 4388.770871
09/12/2026  NTN-B 15/05/2037                      7.4000 4352.454828
09/12/2026  NTN-B 15/08/2040                      7.3036 4370.177325
09/12/2026  NTN-B 15/05/2045                      7.2558 4233.168973
09/12/2026  NTN-B 15/08/2050                      7.2744 4226.932837
09/12/2026  NTN-B 15/05/2055                      7.2500 4126.096949
09/12/2026  NTN-B 15/08/2060                      7.2700 4151.788108
```
