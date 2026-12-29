# Rotina diária — rodada de 29/12/2026 06:00 (horário de Brasília)

Etapas com erro: 0. Saída literal de cada etapa abaixo.

## 1 documentos dos FIIs (FNET) — OK (206s)

```
período 21/12/2026 a 29/12/2026: 426 documentos listados, 426 novos; resultado: {'texto': 228, 'lido': 13}
fnet_documentos_2026-12.csv: 3479 -> 3583 linhas
fnet_rendimentos_2026.csv: 656 -> 657 linhas
textos de PDF guardados: 228 documentos
```

## 2 rendimentos novos na base de preços — OK (0s)

```
nada novo: os 471 avisos do FNET já estão em planilhas/rendimentos.csv
```

## 3 preços dos FIIs (B3) — OK (3s)

```
tabela ia até 23/12/2026; arquivos da B3 baixados: 1; sem arquivo (feriado ou ainda não publicado): 24/12 (404), 25/12 (404), 29/12 (404)
planilhas/tecnico/b3_cotahist_fii_diario.csv: 6992 -> 7283 linhas; ia até 23/12/2026; pregões acrescentados: 28/12; 291 códigos
acrescentados em planilhas/precos_2026.csv: 253 linhas, 1 pregões (28/12), 253 fundos; com negócio: 224
valor patrimonial novo da CVM aplicado: 0 linhas
códigos negociados que não estão na tabela (não acrescentados): ['AFHF11', 'APTO11', 'ARXD11', 'BPMW16', 'BSLT11', 'BTCI11', 'BTHF11', 'BTHI11', 'CPSH11', 'CXTL11', 'DAMT11', 'DAYM11', 'EBTA11', 'EDGA11', 'FAMB11', 'FYTO11', 'GARE12', 'GATT11', 'GRUB11', 'GSRF11', 'GZIT11', 'HCTR11', 'HUSC11', 'IBCR11', 'INHF11', 'JCCJ11', 'KNUQ11', 'LASC11', 'LMAI11', 'LRDI11', 'MAGM11', 'MCLO11', 'MCRE11', 'ONDA11', 'PCIP11', 'PLAG11', 'PMLL11', 'PQDP11', 'PSEC11', 'RBIC11', 'RBLG11', 'RBRY11', 'RECD11', 'RRES11', 'RSRV11', 'RTEL16', 'RZLC11', 'RZZR11', 'SMRE11', 'SNEL11', 'SPTW11', 'STAY11', 'TRUE11', 'TRXF11', 'TVRI11', 'VIML11', 'VTOT11', 'VVMR11', 'XLPR11', 'XPML11', 'ZAGH11']
variação de mais de 25% no fechamento (conferir): []
```

## 4 mercado de fundos e CDI — OK (2s)

```
mercado.csv: +1 dias       data  selic_ano (%)  selic_liquida_ano (%)  indice_mercado  fundos_negociados  mediana_preco_sobre_valor_patrimonial
28/12/2026          13.75                11.3438          1.6422                224                                 0.7734
cdi.csv: +1 dias       data  cdi_ao_dia (%)  cdi_ao_ano (%)  indice_100_do_cdi  indice_105_do_cdi
24/12/2026        0.050788           13.65           2.437793           2.548839
```

## 5 dólar, IFIX e Ibovespa — OK (8s)

```
indicadores_diarios.csv: 2504 -> 2505 linhas (dólar: Banco Central; IFIX e Ibovespa: B3, desde 2017); dias sem valor: {'dolar_ptax_venda (R$)': 0, 'ifix (pontos)': 26, 'ibovespa (pontos)': 26}
últimos dias:
      data  dolar_ptax_venda (R$)  ifix (pontos)  ibovespa (pontos)
23/12/2026                 5.6568        3626.87          166987.43
24/12/2026                 5.6779            NaN                NaN
28/12/2026                 5.6691        3607.95          166996.88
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
focus.csv: 14856 -> 14876 linhas (desde 08/12/2026)
      data indicador  ano_referencia  mediana
23/12/2026     Selic            2027  12.7500
24/12/2026    Câmbio            2026   5.6750
24/12/2026    Câmbio            2027   5.5500
24/12/2026      IPCA            2026   5.2133
24/12/2026      IPCA            2027   5.3818
24/12/2026     Selic            2027  12.7500
```

## 8 juros dos títulos públicos (ANBIMA) — OK (1s)

```
titulos_publicos_anbima.csv: 1450 -> 1500 linhas
arquivos da ANBIMA lidos: 1; sem arquivo: 25/12 (404), 29/12 (404)
juro_real_10_anos.csv: 2483 -> 2484 linhas
NTN-B (juro real, IPCA+) em 28/12/2026:
      data titulo vencimento  taxa_indicativa (% ao ano)     pu (R$)
28/12/2026  NTN-B 15/05/2027                      2.5902 4897.848426
28/12/2026  NTN-B 15/08/2028                      6.6800 4860.560443
28/12/2026  NTN-B 15/05/2029                      6.8799 4754.863924
28/12/2026  NTN-B 15/08/2030                      7.0856 4755.781354
28/12/2026  NTN-B 15/05/2031                      7.1857 4642.865482
28/12/2026  NTN-B 15/08/2032                      7.3439 4630.357700
28/12/2026  NTN-B 15/05/2033                      7.3563 4528.494212
28/12/2026  NTN-B 15/05/2035                      7.3726 4454.302508
28/12/2026  NTN-B 15/05/2037                      7.3867 4387.229289
28/12/2026  NTN-B 15/08/2040                      7.3352 4389.073755
28/12/2026  NTN-B 15/05/2045                      7.2793 4252.597718
28/12/2026  NTN-B 15/08/2050                      7.2700 4258.500968
28/12/2026  NTN-B 15/05/2055                      7.2283 4165.658069
28/12/2026  NTN-B 15/08/2060                      7.2500 4191.038682
```
