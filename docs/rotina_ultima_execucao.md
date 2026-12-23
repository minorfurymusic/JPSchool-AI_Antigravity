# Rotina diária — rodada de 23/12/2026 05:12 (horário de Brasília)

Etapas com erro: 0. Saída literal de cada etapa abaixo.

## 1 documentos dos FIIs (FNET) — OK (155s)

```
período 18/12/2026 a 23/12/2026: 343 documentos listados, 343 novos; resultado: {'texto': 179, 'lido': 21}
fnet_documentos_2026-12.csv: 3260 -> 3349 linhas
fnet_rendimentos_2026.csv: 650 -> 654 linhas
textos de PDF guardados: 179 documentos
```

## 2 rendimentos novos na base de preços — OK (0s)

```
nada novo: os 470 avisos do FNET já estão em planilhas/rendimentos.csv
```

## 3 preços dos FIIs (B3) — OK (3s)

```
tabela ia até 21/12/2026; arquivos da B3 baixados: 1; sem arquivo (feriado ou ainda não publicado): 23/12 (404)
planilhas/tecnico/b3_cotahist_fii_diario.csv: 6435 -> 6710 linhas; ia até 21/12/2026; pregões acrescentados: 22/12; 275 códigos
acrescentados em planilhas/precos_2026.csv: 253 linhas, 1 pregões (22/12), 253 fundos; com negócio: 215
valor patrimonial novo da CVM aplicado: 0 linhas
códigos negociados que não estão na tabela (não acrescentados): ['AFHF11', 'APTO11', 'ARXD11', 'BPMW16', 'BSLT11', 'BTCI11', 'BTHF11', 'BTHI11', 'CPHG11', 'CPSH11', 'CXTL11', 'DAMT11', 'DAYM11', 'EDGA11', 'FAMB11', 'FYTO11', 'GARE12', 'GATT11', 'GSRF11', 'GZIT11', 'HCTR11', 'HUSC11', 'IBCR11', 'INHF11', 'JCCJ11', 'KNUQ11', 'LRDI11', 'LSII11', 'MAGM11', 'MCLO11', 'MCRE11', 'ONDA11', 'PCIP11', 'PLAG11', 'PMLL11', 'PMRL11', 'PQDP11', 'PSEC11', 'RBIC11', 'RBRY11', 'RECD11', 'RSRV11', 'RZLC11', 'RZZR11', 'SMRE11', 'SNEL11', 'SPTW11', 'STAY11', 'TRUE11', 'TRXF11', 'TSNC11', 'TVRI11', 'VIML11', 'VTOT11', 'VVMR11', 'XLPR11', 'XPML11', 'ZAGH11']
variação de mais de 25% no fechamento (conferir): []
```

## 4 mercado de fundos e CDI — OK (2s)

```
mercado.csv: +1 dias       data  selic_ano (%)  selic_liquida_ano (%)  indice_mercado  fundos_negociados  mediana_preco_sobre_valor_patrimonial
22/12/2026          13.75                11.3438          1.6247                215                                 0.7611
cdi.csv: +1 dias       data  cdi_ao_dia (%)  cdi_ao_ano (%)  indice_100_do_cdi  indice_105_do_cdi
21/12/2026        0.050788           13.65           2.434083           2.544766
```

## 5 dólar, IFIX e Ibovespa — OK (7s)

```
indicadores_diarios.csv: 2501 -> 2502 linhas (dólar: Banco Central; IFIX e Ibovespa: B3, desde 2017); dias sem valor: {'dolar_ptax_venda (R$)': 0, 'ifix (pontos)': 25, 'ibovespa (pontos)': 25}
últimos dias:
      data  dolar_ptax_venda (R$)  ifix (pontos)  ibovespa (pontos)
18/12/2026                 5.6807        3468.77          165061.41
21/12/2026                 5.6759        3548.22          167388.40
22/12/2026                 5.6635        3561.16          165944.87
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
focus.csv: 14856 -> 14856 linhas (desde 08/12/2026)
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
titulos_publicos_anbima.csv: 1300 -> 1350 linhas
arquivos da ANBIMA lidos: 1; sem arquivo: 23/12 (404)
juro_real_10_anos.csv: 2480 -> 2481 linhas
NTN-B (juro real, IPCA+) em 22/12/2026:
      data titulo vencimento  taxa_indicativa (% ao ano)     pu (R$)
22/12/2026  NTN-B 15/05/2027                      2.7500 4889.076358
22/12/2026  NTN-B 15/08/2028                      6.7431 4848.078025
22/12/2026  NTN-B 15/05/2029                      6.9023 4744.687170
22/12/2026  NTN-B 15/08/2030                      7.1000 4745.651780
22/12/2026  NTN-B 15/05/2031                      7.1874 4634.649622
22/12/2026  NTN-B 15/08/2032                      7.3500 4621.125883
22/12/2026  NTN-B 15/05/2033                      7.3653 4518.666045
22/12/2026  NTN-B 15/05/2035                      7.3552 4451.335294
22/12/2026  NTN-B 15/05/2037                      7.3390 4394.581661
22/12/2026  NTN-B 15/08/2040                      7.2548 4411.243983
22/12/2026  NTN-B 15/05/2045                      7.2200 4270.775623
22/12/2026  NTN-B 15/08/2050                      7.2191 4275.233946
22/12/2026  NTN-B 15/05/2055                      7.1800 4182.741746
22/12/2026  NTN-B 15/08/2060                      7.2072 4205.983572
```
