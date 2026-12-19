# Rotina diária — rodada de 19/12/2026 04:20 (horário de Brasília)

Etapas com erro: 0. Saída literal de cada etapa abaixo.

## 1 documentos dos FIIs (FNET) — OK (225s)

```
período 14/12/2026 a 19/12/2026: 1611 documentos listados, 1611 novos; resultado: {'lido': 81, 'texto': 236}
fnet_documentos_2026-12.csv: 3006 -> 3153 linhas
fnet_rendimentos_2026.csv: 628 -> 643 linhas
textos de PDF guardados: 236 documentos
```

## 2 rendimentos novos na base de preços — OK (0s)

```
planilhas/rendimentos.csv: +2 avisos novos do FNET (data conhecida = dia da entrega; depois das 18h, pregão seguinte)
```

## 3 preços dos FIIs (B3) — OK (4s)

```
tabela ia até 17/12/2026; arquivos da B3 baixados: 1; sem arquivo (feriado ou ainda não publicado): nenhum
planilhas/tecnico/b3_cotahist_fii_diario.csv: 5875 -> 6152 linhas; ia até 17/12/2026; pregões acrescentados: 18/12; 277 códigos
acrescentados em planilhas/precos_2026.csv: 253 linhas, 1 pregões (18/12), 253 fundos; com negócio: 219
valor patrimonial novo da CVM aplicado: 0 linhas
códigos negociados que não estão na tabela (não acrescentados): ['AFHF11', 'APTO11', 'ARXD11', 'BSLT11', 'BTCI11', 'BTHF11', 'BTHI11', 'CPHG11', 'CPSH11', 'DAMT11', 'DAYM11', 'EDGA11', 'FAMB11', 'FYTO11', 'GARE12', 'GATT11', 'GZIT11', 'HCTR11', 'IBCR11', 'INHF11', 'JCCJ11', 'KNUQ11', 'LASC11', 'LMAI11', 'LRDI11', 'LSII11', 'MAGM11', 'MCLO11', 'MCRE11', 'ONDA11', 'PCIP11', 'PLAG11', 'PMLL11', 'PQDP11', 'PSEC11', 'RBIC11', 'RBRY11', 'RECD11', 'RJDA11', 'RSRV11', 'RTEL16', 'RZLC11', 'RZZR11', 'SMRE11', 'SNEL11', 'SPTW11', 'STAY11', 'TRUE11', 'TRXF11', 'TVRI11', 'VIML11', 'VTOT11', 'VVMR11', 'XPML11', 'ZAGH11']
variação de mais de 25% no fechamento (conferir): []
```

## 4 mercado de fundos e CDI — OK (2s)

```
mercado.csv: +1 dias       data  selic_ano (%)  selic_liquida_ano (%)  indice_mercado  fundos_negociados  mediana_preco_sobre_valor_patrimonial
18/12/2026          13.75                11.3438           1.605                219                                  0.747
cdi.csv: +1 dias       data  cdi_ao_dia (%)  cdi_ao_ano (%)  indice_100_do_cdi  indice_105_do_cdi
17/12/2026        0.050788           13.65           2.431612           2.542054
```

## 5 dólar, IFIX e Ibovespa — OK (11s)

```
indicadores_diarios.csv: 2499 -> 2500 linhas (dólar: Banco Central; IFIX e Ibovespa: B3, desde 2017); dias sem valor: {'dolar_ptax_venda (R$)': 0, 'ifix (pontos)': 25, 'ibovespa (pontos)': 25}
últimos dias:
      data  dolar_ptax_venda (R$)  ifix (pontos)  ibovespa (pontos)
16/12/2026                 5.7691        3453.31          163610.00
17/12/2026                 5.7256        3425.42          165026.19
18/12/2026                 5.6807        3468.77          165061.41
```

## 6 IPCA e IGP-M — OK (2s)

```
indicadores_mensais.csv: 119 meses, último 11/2026
    mes  ipca_mes (%)  igpm_mes (%)  ipca_12_meses (%)  igpm_12_meses (%)
10/2026          0.14          1.47               4.63               5.25
11/2026          0.36          1.24               4.82               6.26
```

## 7 Boletim Focus — OK (1s)

```
focus.csv: 14831 -> 14831 linhas (desde 01/12/2026)
      data indicador  ano_referencia  mediana
10/12/2026     Selic            2027  13.0000
11/12/2026    Câmbio            2026   5.6000
11/12/2026    Câmbio            2027   5.5022
11/12/2026      IPCA            2026   5.2000
11/12/2026      IPCA            2027   5.3188
11/12/2026     Selic            2027  13.0000
```

## 8 juros dos títulos públicos (ANBIMA) — OK (1s)

```
titulos_publicos_anbima.csv: 1200 -> 1250 linhas
arquivos da ANBIMA lidos: 1; sem arquivo: nenhum
juro_real_10_anos.csv: 2478 -> 2479 linhas
NTN-B (juro real, IPCA+) em 18/12/2026:
      data titulo vencimento  taxa_indicativa (% ao ano)     pu (R$)
18/12/2026  NTN-B 15/05/2027                      2.7962 4883.536904
18/12/2026  NTN-B 15/08/2028                      6.8200 4836.540947
18/12/2026  NTN-B 15/05/2029                      6.9839 4730.579450
18/12/2026  NTN-B 15/08/2030                      7.1962 4725.798331
18/12/2026  NTN-B 15/05/2031                      7.2746 4614.130183
18/12/2026  NTN-B 15/08/2032                      7.4100 4602.927881
18/12/2026  NTN-B 15/05/2033                      7.4207 4500.414354
18/12/2026  NTN-B 15/05/2035                      7.4147 4429.378526
18/12/2026  NTN-B 15/05/2037                      7.3346 4390.242404
18/12/2026  NTN-B 15/08/2040                      7.2300 4414.757029
18/12/2026  NTN-B 15/05/2045                      7.2130 4268.278304
18/12/2026  NTN-B 15/08/2050                      7.2100 4274.028116
18/12/2026  NTN-B 15/05/2055                      7.1719 4181.426899
18/12/2026  NTN-B 15/08/2060                      7.2100 4199.098338
```
