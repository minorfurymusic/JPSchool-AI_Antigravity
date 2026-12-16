# Rotina diária — rodada de 16/12/2026 10:05 (horário de Brasília)

Etapas com erro: 0. Saída literal de cada etapa abaixo.

## 1 documentos dos FIIs (FNET) — OK (225s)

```
período 08/12/2026 a 16/12/2026: 2134 documentos listados, 2134 novos; resultado: {'texto': 305, 'lido': 100}
fnet_documentos_2026-12.csv: 1542 -> 2797 linhas
fnet_rendimentos_2026.csv: 539 -> 590 linhas
textos de PDF guardados: 305 documentos
```

## 2 rendimentos novos na base de preços — OK (1s)

```
planilhas/rendimentos.csv: +38 avisos novos do FNET (data conhecida = dia da entrega; depois das 18h, pregão seguinte)
planilhas/precos_2026.csv: rendimento corrigido em 7 linhas já gravadas:
 fundo       data  rendimento antes  rendimento novo
AJFI11 14/12/2026            0.0620            0.057
CPLG11 14/12/2026            0.1300            0.150
GLCR11 14/12/2026            0.6500            0.800
IVBP11 14/12/2026            0.0564            0.080
MIDW11 14/12/2026            0.1100            0.100
RZAT11 14/12/2026            1.0000            0.950
SHPP11 14/12/2026            0.0600            0.050
```

## 3 preços dos FIIs (B3) — OK (3s)

```
tabela ia até 14/12/2026; arquivos da B3 baixados: 1; sem arquivo (feriado ou ainda não publicado): 16/12 (404)
planilhas/tecnico/b3_cotahist_fii_diario.csv: 5051 -> 5328 linhas; ia até 14/12/2026; pregões acrescentados: 15/12; 277 códigos
acrescentados em planilhas/precos_2026.csv: 253 linhas, 1 pregões (15/12), 253 fundos; com negócio: 216
valor patrimonial novo da CVM aplicado: 0 linhas
códigos negociados que não estão na tabela (não acrescentados): ['AFHF11', 'APTO11', 'ARXD11', 'BSLT11', 'BTCI11', 'BTHF11', 'BTHI11', 'CPSH11', 'CXTL11', 'DAYM11', 'EDGA11', 'FYTO11', 'GATT11', 'GSRF11', 'GZIT11', 'HCTR11', 'HUSC11', 'IBCR11', 'INHF11', 'JCCJ11', 'KNUQ11', 'LASC11', 'LMAI11', 'MAGM11', 'MCLO11', 'MCRE11', 'ONDA11', 'PCIP11', 'PLAG11', 'PLTB11', 'PMLL11', 'PMRL11', 'PQDP11', 'PSEC11', 'RBIC11', 'RBRY11', 'RECD11', 'RZLC11', 'RZZR11', 'SEQR11', 'SMRE11', 'SNEL11', 'SPTW11', 'STAY11', 'TRPL11', 'TRUE11', 'TRXF11', 'TSNC11', 'TVRI11', 'VIML11', 'VTOT11', 'VVMR11', 'XLPR11', 'XPML11', 'ZAGH11']
variação de mais de 25% no fechamento (conferir): []
```

## 4 mercado de fundos e CDI — OK (3s)

```
mercado.csv: +1 dias       data  selic_ano (%)  selic_liquida_ano (%)  indice_mercado  fundos_negociados  mediana_preco_sobre_valor_patrimonial
15/12/2026          13.75                11.3438          1.6041                216                                 0.7573
cdi.csv: +1 dias       data  cdi_ao_dia (%)  cdi_ao_ano (%)  indice_100_do_cdi  indice_105_do_cdi
15/12/2026        0.050788           13.65           2.429144           2.539345
```

## 5 dólar, IFIX e Ibovespa — OK (8s)

```
indicadores_diarios.csv: 2497 -> 2497 linhas (dólar: Banco Central; IFIX e Ibovespa: B3, desde 2017); dias sem valor: {'dolar_ptax_venda (R$)': 0, 'ifix (pontos)': 25, 'ibovespa (pontos)': 25}
últimos dias:
      data  dolar_ptax_venda (R$)  ifix (pontos)  ibovespa (pontos)
11/12/2026                 5.7407        3506.56          165174.38
14/12/2026                 5.7686        3507.25          163550.43
15/12/2026                 5.7868        3471.20          162465.66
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
focus.csv: 14831 -> 14831 linhas (desde 01/12/2026)
      data indicador  ano_referencia  mediana
10/12/2026     Selic            2027  13.0000
11/12/2026    Câmbio            2026   5.6000
11/12/2026    Câmbio            2027   5.5022
11/12/2026      IPCA            2026   5.2000
11/12/2026      IPCA            2027   5.3188
11/12/2026     Selic            2027  13.0000
```

## 8 juros dos títulos públicos (ANBIMA) — OK (0s)

```
titulos_publicos_anbima.csv: 1050 -> 1100 linhas
arquivos da ANBIMA lidos: 1; sem arquivo: 16/12 (404)
juro_real_10_anos.csv: 2475 -> 2476 linhas
NTN-B (juro real, IPCA+) em 15/12/2026:
      data titulo vencimento  taxa_indicativa (% ao ano)     pu (R$)
15/12/2026  NTN-B 15/05/2027                      2.9146 4874.224947
15/12/2026  NTN-B 15/08/2028                      6.8728 4823.626213
15/12/2026  NTN-B 15/05/2029                      7.0356 4716.407482
15/12/2026  NTN-B 15/08/2030                      7.3000 4701.840526
15/12/2026  NTN-B 15/05/2031                      7.3611 4590.775276
15/12/2026  NTN-B 15/08/2032                      7.4969 4576.332865
15/12/2026  NTN-B 15/05/2033                      7.5000 4473.966592
15/12/2026  NTN-B 15/05/2035                      7.4866 4401.275520
15/12/2026  NTN-B 15/05/2037                      7.3900 4364.333606
15/12/2026  NTN-B 15/08/2040                      7.2500 4398.755883
15/12/2026  NTN-B 15/05/2045                      7.2059 4263.073866
15/12/2026  NTN-B 15/08/2050                      7.2430 4250.135574
15/12/2026  NTN-B 15/05/2055                      7.2019 4158.283759
15/12/2026  NTN-B 15/08/2060                      7.2300 4180.620396
```
