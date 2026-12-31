# Rotina diária — rodada de 31/12/2026 05:53 (horário de Brasília)

Etapas com erro: 0. Saída literal de cada etapa abaixo.

## 1 documentos dos FIIs (FNET) — OK (195s)

```
período 26/12/2026 a 31/12/2026: 689 documentos listados, 689 novos; resultado: {'texto': 293, 'lido': 225}
fnet_documentos_2026-12.csv: 3700 -> 4168 linhas
fnet_rendimentos_2026.csv: 665 -> 917 linhas
textos de PDF guardados: 293 documentos
```

## 2 rendimentos novos na base de preços — OK (0s)

```
planilhas/rendimentos.csv: +221 avisos novos do FNET (data conhecida = dia da entrega; depois das 18h, pregão seguinte)
```

## 3 preços dos FIIs (B3) — OK (4s)

```
tabela ia até 29/12/2026; arquivos da B3 baixados: 1; sem arquivo (feriado ou ainda não publicado): 31/12 (404)
planilhas/tecnico/b3_cotahist_fii_diario.csv: 7567 -> 7842 linhas; ia até 29/12/2026; pregões acrescentados: 30/12; 275 códigos
acrescentados em planilhas/precos_2026.csv: 253 linhas, 1 pregões (30/12), 253 fundos; com negócio: 211
valor patrimonial novo da CVM aplicado: 0 linhas
códigos negociados que não estão na tabela (não acrescentados): ['AFHF11', 'APTO11', 'ARXD11', 'BGRB11', 'BSLT11', 'BTCI11', 'BTHF11', 'BTHI11', 'CPHG11', 'CPSH11', 'CXTL11', 'DAMT11', 'DAYM11', 'EDGA11', 'FAMB11', 'FYTO11', 'GARE12', 'GATT11', 'GZIT11', 'HCTR11', 'IBCR11', 'INHF11', 'JCCJ11', 'KNUQ11', 'LASC11', 'LMAI11', 'MAGM11', 'MCLO11', 'MCRE11', 'ONDA11', 'PCIP11', 'PLAG11', 'PMLL11', 'PQDP11', 'PSEC11', 'RBIC11', 'RBRY11', 'RECD11', 'RZZR11', 'SMRE11', 'SNEL11', 'SPTW11', 'STAY11', 'TRPL11', 'TRUE11', 'TRXF11', 'TVRI11', 'VCTH11', 'VIML11', 'VTOT11', 'VVMR11', 'XLPR11', 'XPML11', 'ZAGH11']
variação de mais de 25% no fechamento (conferir): [('FIVN11', datetime.date(2026, 12, 30), np.float64(2.78), np.float64(4.02)), ('IBBP11', datetime.date(2026, 12, 30), np.float64(6.2), np.float64(7.79)), ('VVRI11', datetime.date(2026, 12, 30), np.float64(5.99), np.float64(10.94))]
```

## 4 mercado de fundos e CDI — OK (2s)

```
mercado.csv: +1 dias       data  selic_ano (%)  selic_liquida_ano (%)  indice_mercado  fundos_negociados  mediana_preco_sobre_valor_patrimonial
30/12/2026          13.75                11.3438          1.6503                211                                 0.7816
cdi.csv: +1 dias       data  cdi_ao_dia (%)  cdi_ao_ano (%)  indice_100_do_cdi  indice_105_do_cdi
29/12/2026        0.050788           13.65            2.44027           2.551558
```

## 5 dólar, IFIX e Ibovespa — OK (8s)

```
indicadores_diarios.csv: 2506 -> 2507 linhas (dólar: Banco Central; IFIX e Ibovespa: B3, desde 2017); dias sem valor: {'dolar_ptax_venda (R$)': 0, 'ifix (pontos)': 26, 'ibovespa (pontos)': 26}
últimos dias:
      data  dolar_ptax_venda (R$)  ifix (pontos)  ibovespa (pontos)
28/12/2026                 5.6691        3607.95          166996.88
29/12/2026                 5.6797        3639.01          168224.93
30/12/2026                 5.6768        3625.52          168104.04
```

## 6 IPCA e IGP-M — OK (2s)

```
indicadores_mensais.csv: 120 meses, último 12/2026
    mes  ipca_mes (%)  igpm_mes (%)  ipca_12_meses (%)  igpm_12_meses (%)
11/2026          0.36          1.24               4.82               6.26
12/2026           NaN          0.43                NaN               6.73
```

## 7 Boletim Focus — OK (1s)

```
focus.csv: 14876 -> 14876 linhas (desde 14/12/2026)
      data indicador  ano_referencia  mediana
23/12/2026     Selic            2027  12.7500
24/12/2026    Câmbio            2026   5.6750
24/12/2026    Câmbio            2027   5.5500
24/12/2026      IPCA            2026   5.2133
24/12/2026      IPCA            2027   5.3818
24/12/2026     Selic            2027  12.7500
```

## 8 juros dos títulos públicos (ANBIMA) — OK (0s)

```
titulos_publicos_anbima.csv: 1550 -> 1600 linhas
arquivos da ANBIMA lidos: 1; sem arquivo: 31/12 (404)
juro_real_10_anos.csv: 2485 -> 2486 linhas
NTN-B (juro real, IPCA+) em 30/12/2026:
      data titulo vencimento  taxa_indicativa (% ao ano)     pu (R$)
30/12/2026  NTN-B 15/05/2027                      2.5308 4903.238857
30/12/2026  NTN-B 15/08/2028                      6.5905 4872.654598
30/12/2026  NTN-B 15/05/2029                      6.8126 4767.260750
30/12/2026  NTN-B 15/08/2030                      6.9705 4778.094778
30/12/2026  NTN-B 15/05/2031                      7.0901 4664.568199
30/12/2026  NTN-B 15/08/2032                      7.2777 4649.600513
30/12/2026  NTN-B 15/05/2033                      7.3297 4540.092234
30/12/2026  NTN-B 15/05/2035                      7.3739 4459.509944
30/12/2026  NTN-B 15/05/2037                      7.3860 4392.929218
30/12/2026  NTN-B 15/08/2040                      7.3396 4392.919605
30/12/2026  NTN-B 15/05/2045                      7.2900 4253.298111
30/12/2026  NTN-B 15/08/2050                      7.2703 4263.646674
30/12/2026  NTN-B 15/05/2055                      7.2072 4181.382082
30/12/2026  NTN-B 15/08/2060                      7.2552 4193.552339
```
