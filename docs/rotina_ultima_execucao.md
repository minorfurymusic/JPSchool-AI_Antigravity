# Rotina diária — rodada de 03/12/2026 23:46 (horário de Brasília)

Etapas com erro: 0. Saída literal de cada etapa abaixo.

## 1 documentos dos FIIs (FNET) — OK (264s)

```
período 29/11/2026 a 03/12/2026: 760 documentos listados, 760 novos; resultado: {'texto': 334, 'lido': 230}
fnet_documentos_2026-11.csv: 1584 -> 1584 linhas
fnet_documentos_2026-12.csv: 213 -> 284 linhas
fnet_rendimentos_2026.csv: 378 -> 383 linhas
textos de PDF guardados: 334 documentos
```

## 2 rendimentos novos na base de preços — OK (0s)

```
planilhas/rendimentos.csv: +4 avisos novos do FNET (data conhecida = dia da entrega; depois das 18h, pregão seguinte)
```

## 3 preços dos FIIs (B3) — OK (4s)

```
tabela ia até 01/12/2026; arquivos da B3 baixados: 2; sem arquivo (feriado ou ainda não publicado): nenhum
planilhas/tecnico/b3_cotahist_fii_diario.csv: 2530 -> 3090 linhas; ia até 01/12/2026; pregões acrescentados: 02/12, 03/12; 298 códigos
acrescentados em planilhas/precos_2026.csv: 506 linhas, 2 pregões (02/12, 03/12), 253 fundos; com negócio: 438
valor patrimonial novo da CVM aplicado: 0 linhas
códigos negociados que não estão na tabela (não acrescentados): ['AFHF11', 'APTO11', 'ARXD11', 'BGRB11', 'BSLT11', 'BTCI11', 'BTHF11', 'BTHI11', 'CPSH11', 'DAMT11', 'DAYM11', 'EDGA11', 'FAMB11', 'FYTO11', 'GSRF11', 'GZIT11', 'HCTR11', 'HUSC11', 'IBCR11', 'INHF11', 'JCCJ11', 'KNUQ11', 'LASC11', 'LMAI11', 'LRDI11', 'MAGM11', 'MCRE11', 'ONDA11', 'PCIP11', 'PLAG11', 'PMLL11', 'PMRL11', 'PQDP11', 'PSEC11', 'RBIC11', 'RBRY11', 'RECD11', 'RSRV11', 'RTEL16', 'RZLC11', 'RZZR11', 'SEQR11', 'SMRE11', 'SNEL11', 'SPG215', 'SPTW11', 'TRPL11', 'TRUE11', 'TRXF11', 'TVRI11', 'VCTH11', 'VIML11', 'VTOT11', 'VVMR11', 'XLPR11', 'XPML11', 'ZAGH11']
variação de mais de 25% no fechamento (conferir): []
```

## 4 mercado de fundos e CDI — OK (3s)

```
mercado.csv: +2 dias       data  selic_ano (%)  selic_liquida_ano (%)  indice_mercado  fundos_negociados  mediana_preco_sobre_valor_patrimonial
02/12/2026          13.75                11.3438          1.6352                219                                 0.7950
03/12/2026          13.75                11.3438          1.6257                219                                 0.7843
cdi.csv: +1 dias       data  cdi_ao_dia (%)  cdi_ao_ano (%)  indice_100_do_cdi  indice_105_do_cdi
02/12/2026        0.050788           13.65           2.418069            2.52719
```

## 5 dólar, IFIX e Ibovespa — OK (9s)

```
indicadores_diarios.csv: 2488 -> 2489 linhas (dólar: Banco Central; IFIX e Ibovespa: B3, desde 2017); dias sem valor: {'dolar_ptax_venda (R$)': 0, 'ifix (pontos)': 25, 'ibovespa (pontos)': 25}
últimos dias:
      data  dolar_ptax_venda (R$)  ifix (pontos)  ibovespa (pontos)
01/12/2026                 5.5686        3615.97          174631.18
02/12/2026                 5.5912        3617.73          172625.31
03/12/2026                 5.6065        3583.26          170703.08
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
titulos_publicos_anbima.csv: 650 -> 700 linhas
arquivos da ANBIMA lidos: 1; sem arquivo: nenhum
juro_real_10_anos.csv: 2467 -> 2468 linhas
NTN-B (juro real, IPCA+) em 03/12/2026:
      data titulo vencimento  taxa_indicativa (% ao ano)     pu (R$)
03/12/2026  NTN-B 15/05/2027                      3.4000 4852.138011
03/12/2026  NTN-B 15/08/2028                      7.0607 4792.439903
03/12/2026  NTN-B 15/05/2029                      7.2019 4682.307848
03/12/2026  NTN-B 15/08/2030                      7.3600 4675.454187
03/12/2026  NTN-B 15/05/2031                      7.3941 4567.813937
03/12/2026  NTN-B 15/08/2032                      7.4602 4566.173459
03/12/2026  NTN-B 15/05/2033                      7.4551 4466.754731
03/12/2026  NTN-B 15/05/2035                      7.4467 4395.147611
03/12/2026  NTN-B 15/05/2037                      7.3147 4371.300891
03/12/2026  NTN-B 15/08/2040                      7.2457 4383.764700
03/12/2026  NTN-B 15/05/2045                      7.2235 4239.464781
03/12/2026  NTN-B 15/08/2050                      7.2303 4240.110450
03/12/2026  NTN-B 15/05/2055                      7.2109 4138.161655
03/12/2026  NTN-B 15/08/2060                      7.2355 4162.046637
```
