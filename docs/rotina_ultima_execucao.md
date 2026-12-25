# Rotina diária — rodada de 25/12/2026 05:27 (horário de Brasília)

Etapas com erro: 0. Saída literal de cada etapa abaixo.

## 1 documentos dos FIIs (FNET) — OK (184s)

```
período 20/12/2026 a 25/12/2026: 326 documentos listados, 326 novos; resultado: {'texto': 176, 'lido': 12}
fnet_documentos_2026-12.csv: 3449 -> 3479 linhas
fnet_rendimentos_2026.csv: 656 -> 656 linhas
textos de PDF guardados: 176 documentos
```

## 2 rendimentos novos na base de preços — OK (0s)

```
nada novo: os 471 avisos do FNET já estão em planilhas/rendimentos.csv
```

## 3 preços dos FIIs (B3) — OK (1s)

```
tabela ia até 23/12/2026; arquivos da B3 baixados: 0; sem arquivo (feriado ou ainda não publicado): 24/12 (404), 25/12 (404)
```

## 4 mercado de fundos e CDI — OK (2s)

```
mercado.csv: +1 dias       data  selic_ano (%)  selic_liquida_ano (%)  indice_mercado  fundos_negociados  mediana_preco_sobre_valor_patrimonial
23/12/2026          13.75                11.3438           1.644                217                                 0.7774
cdi.csv: +2 dias       data  cdi_ao_dia (%)  cdi_ao_ano (%)  indice_100_do_cdi  indice_105_do_cdi
22/12/2026        0.050788           13.65           2.435319           2.546123
23/12/2026        0.050788           13.65           2.436556           2.547481
```

## 5 dólar, IFIX e Ibovespa — OK (6s)

```
indicadores_diarios.csv: 2502 -> 2504 linhas (dólar: Banco Central; IFIX e Ibovespa: B3, desde 2017); dias sem valor: {'dolar_ptax_venda (R$)': 0, 'ifix (pontos)': 26, 'ibovespa (pontos)': 26}
últimos dias:
      data  dolar_ptax_venda (R$)  ifix (pontos)  ibovespa (pontos)
22/12/2026                 5.6635        3561.16          165944.87
23/12/2026                 5.6568        3626.87          166987.43
24/12/2026                 5.6779            NaN                NaN
```

## 6 IPCA e IGP-M — OK (1s)

```
indicadores_mensais.csv: 119 meses, último 11/2026
    mes  ipca_mes (%)  igpm_mes (%)  ipca_12_meses (%)  igpm_12_meses (%)
10/2026          0.14          1.47               4.63               5.25
11/2026          0.36          1.24               4.82               6.26
```

## 7 Boletim Focus — OK (0s)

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
titulos_publicos_anbima.csv: 1400 -> 1450 linhas
arquivos da ANBIMA lidos: 1; sem arquivo: 25/12 (404)
juro_real_10_anos.csv: 2482 -> 2483 linhas
NTN-B (juro real, IPCA+) em 24/12/2026:
      data titulo vencimento  taxa_indicativa (% ao ano)     pu (R$)
24/12/2026  NTN-B 15/05/2027                      2.7209 4893.304076
24/12/2026  NTN-B 15/08/2028                      6.6900 4856.950747
24/12/2026  NTN-B 15/05/2029                      6.8700 4752.961307
24/12/2026  NTN-B 15/08/2030                      7.0596 4756.586557
24/12/2026  NTN-B 15/05/2031                      7.1472 4646.431792
24/12/2026  NTN-B 15/08/2032                      7.3008 4636.242680
24/12/2026  NTN-B 15/05/2033                      7.3128 4535.412729
24/12/2026  NTN-B 15/05/2035                      7.3268 4463.997716
24/12/2026  NTN-B 15/05/2037                      7.3314 4401.821087
24/12/2026  NTN-B 15/08/2040                      7.2603 4414.041299
24/12/2026  NTN-B 15/05/2045                      7.2281 4271.960330
24/12/2026  NTN-B 15/08/2050                      7.2293 4275.081406
24/12/2026  NTN-B 15/05/2055                      7.1929 4180.820119
24/12/2026  NTN-B 15/08/2060                      7.2175 4205.241336
```
