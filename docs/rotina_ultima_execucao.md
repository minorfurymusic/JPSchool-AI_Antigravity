# Rotina diária — rodada de 09/12/2026 11:05 (horário de Brasília)

Etapas com erro: 0. Saída literal de cada etapa abaixo.

## 1 documentos dos FIIs (FNET) — OK (101s)

```
período 05/12/2026 a 09/12/2026: 389 documentos listados, 389 novos; resultado: {'lido': 63, 'texto': 108, 'sem_texto': 13}
fnet_documentos_2026-12.csv: 668 -> 822 linhas
fnet_rendimentos_2026.csv: 461 -> 487 linhas
textos de PDF guardados: 108 documentos
pendências (PDF só imagem ou erro): 13 — ids 1403602, 1403604, 1403606, 1403608, 1403610, 1403612, 1403615, 1403620, 1403621, 1403625, 1403631, 1403635, 1403637
```

## 2 rendimentos novos na base de preços — OK (0s)

```
planilhas/rendimentos.csv: +9 avisos novos do FNET (data conhecida = dia da entrega; depois das 18h, pregão seguinte)
```

## 3 preços dos FIIs (B3) — OK (4s)

```
tabela ia até 07/12/2026; arquivos da B3 baixados: 1; sem arquivo (feriado ou ainda não publicado): 09/12 (404)
planilhas/tecnico/b3_cotahist_fii_diario.csv: 3653 -> 3936 linhas; ia até 07/12/2026; pregões acrescentados: 08/12; 283 códigos
acrescentados em planilhas/precos_2026.csv: 253 linhas, 1 pregões (08/12), 253 fundos; com negócio: 223
valor patrimonial novo da CVM aplicado: 0 linhas
códigos negociados que não estão na tabela (não acrescentados): ['AFHF11', 'APTO11', 'ARXD11', 'BSLT11', 'BTCI11', 'BTHF11', 'BTHI11', 'CPSH11', 'DAMT11', 'DAYM11', 'EDGA11', 'FAMB11', 'FYTO11', 'GATT11', 'GSRF11', 'GZIT11', 'HCTR11', 'HUSC11', 'IBCR11', 'INHF11', 'JCCJ11', 'KNUQ11', 'LASC11', 'LMAI11', 'MAGM11', 'MCLO11', 'MCRE11', 'ONDA11', 'PCIP11', 'PLAG11', 'PMLL11', 'PMRL11', 'PQDP11', 'PSEC11', 'RBIC11', 'RBRY11', 'RECD11', 'RZLC11', 'RZZR11', 'SEQR11', 'SMRE11', 'SNEL11', 'SPTW11', 'TRUE11', 'TRXF11', 'TVRI11', 'VCTH11', 'VIML11', 'VTOT11', 'VVMR11', 'XLPR11', 'XPML11', 'ZAGH11']
variação de mais de 25% no fechamento (conferir): [('KNRE11', datetime.date(2026, 12, 8), np.float64(0.17), np.float64(0.22))]
```

## 4 mercado de fundos e CDI — OK (3s)

```
mercado.csv: +1 dias       data  selic_ano (%)  selic_liquida_ano (%)  indice_mercado  fundos_negociados  mediana_preco_sobre_valor_patrimonial
08/12/2026          13.75                11.3438          1.6229                223                                 0.7723
cdi.csv: +1 dias       data  cdi_ao_dia (%)  cdi_ao_ano (%)  indice_100_do_cdi  indice_105_do_cdi
08/12/2026        0.050788           13.65           2.422985           2.532585
```

## 5 dólar, IFIX e Ibovespa — OK (6s)

```
indicadores_diarios.csv: 2491 -> 2492 linhas (dólar: Banco Central; IFIX e Ibovespa: B3, desde 2017); dias sem valor: {'dolar_ptax_venda (R$)': 0, 'ifix (pontos)': 25, 'ibovespa (pontos)': 25}
últimos dias:
      data  dolar_ptax_venda (R$)  ifix (pontos)  ibovespa (pontos)
04/12/2026                 5.6934        3591.30          170284.48
07/12/2026                 5.6706        3584.52          168866.78
08/12/2026                 5.7726        3569.49          167726.17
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
titulos_publicos_anbima.csv: 800 -> 850 linhas
arquivos da ANBIMA lidos: 1; sem arquivo: 09/12 (404)
juro_real_10_anos.csv: 2470 -> 2471 linhas
NTN-B (juro real, IPCA+) em 08/12/2026:
      data titulo vencimento  taxa_indicativa (% ao ano)     pu (R$)
08/12/2026  NTN-B 15/05/2027                      3.2350 4859.867936
08/12/2026  NTN-B 15/08/2028                      7.0341 4800.675366
08/12/2026  NTN-B 15/05/2029                      7.2136 4687.410359
08/12/2026  NTN-B 15/08/2030                      7.3820 4678.658280
08/12/2026  NTN-B 15/05/2031                      7.4511 4564.570223
08/12/2026  NTN-B 15/08/2032                      7.5303 4558.244227
08/12/2026  NTN-B 15/05/2033                      7.5378 4454.496925
08/12/2026  NTN-B 15/05/2035                      7.5432 4375.158783
08/12/2026  NTN-B 15/05/2037                      7.4199 4344.280072
08/12/2026  NTN-B 15/08/2040                      7.3397 4354.922293
08/12/2026  NTN-B 15/05/2045                      7.3000 4212.395963
08/12/2026  NTN-B 15/08/2050                      7.3149 4206.117818
08/12/2026  NTN-B 15/05/2055                      7.2920 4103.523743
08/12/2026  NTN-B 15/08/2060                      7.3164 4126.325085
```
