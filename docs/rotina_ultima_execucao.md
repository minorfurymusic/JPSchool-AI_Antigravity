# Rotina diária — rodada de 15/12/2026 18:05 (horário de Brasília)

Etapas com erro: 1. Saída literal de cada etapa abaixo.

## 1 documentos dos FIIs (FNET) — ERRO (86s)

```
Traceback (most recent call last):
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/rotina_diaria.py", line 455, in main
    saida, status = f(), "OK"
                    ^^^
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/rotina_diaria.py", line 245, in etapa_fnet
    res = fnet.coletar(con, hoje_brasil(), desde=desde, pasta=TMP / "fnet")
          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/fii/fnet.py", line 314, in coletar
    lote = list(listar(dia, fim, categoria, buscar))
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/fii/fnet.py", line 117, in listar
    bruto, _ = buscar(url_lista(ini, fim, inicio, categoria))
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/fii/fnet.py", line 78, in buscar
    raise RespostaInesperada(ultimo)
fii.fnet.RespostaInesperada: o FNET respondeu 502

```

## 2 rendimentos novos na base de preços — OK (0s)

```
nada novo: os 398 avisos do FNET já estão em planilhas/rendimentos.csv
```

## 3 preços dos FIIs (B3) — OK (3s)

```
tabela ia até 11/12/2026; arquivos da B3 baixados: 1; sem arquivo (feriado ou ainda não publicado): 15/12 (404)
planilhas/tecnico/b3_cotahist_fii_diario.csv: 4773 -> 5051 linhas; ia até 11/12/2026; pregões acrescentados: 14/12; 278 códigos
acrescentados em planilhas/precos_2026.csv: 253 linhas, 1 pregões (14/12), 253 fundos; com negócio: 219
valor patrimonial novo da CVM aplicado: 0 linhas
códigos negociados que não estão na tabela (não acrescentados): ['AFHF11', 'APTO11', 'ARXD11', 'BSLT11', 'BTCI11', 'BTHF11', 'BTHI11', 'CPSH11', 'DAMT11', 'DAYM11', 'EDGA11', 'FAMB11', 'FYTO11', 'GATT11', 'GSRF11', 'GZIT11', 'HCTR11', 'HUSC11', 'IBCR11', 'INHF11', 'JCCJ11', 'KNUQ11', 'LASC11', 'LMAI11', 'LRDI11', 'MAGM11', 'MCLO11', 'MCRE11', 'ONDA11', 'PCIP11', 'PLAG11', 'PMLL11', 'PMRL11', 'PQDP11', 'PSEC11', 'RBIC11', 'RBRY11', 'RECD11', 'RZLC11', 'SEQR11', 'SMRE11', 'SNEL11', 'SPGM15', 'SPTW11', 'TRUE11', 'TRXF11', 'TSNC11', 'TVRI11', 'VIML11', 'VTOT11', 'XLPR11', 'XPML11', 'ZAGH11']
variação de mais de 25% no fechamento (conferir): []
```

## 4 mercado de fundos e CDI — OK (2s)

```
mercado.csv: +2 dias       data  selic_ano (%)  selic_liquida_ano (%)  indice_mercado  fundos_negociados  mediana_preco_sobre_valor_patrimonial
11/12/2026          13.75                11.3438          1.6123                220                                 0.7619
14/12/2026          13.75                11.3438          1.6131                219                                 0.7582
cdi.csv: +2 dias       data  cdi_ao_dia (%)  cdi_ao_ano (%)  indice_100_do_cdi  indice_105_do_cdi
11/12/2026        0.050788           13.65           2.426679           2.536639
14/12/2026        0.050788           13.65           2.427911           2.537991
```

## 5 dólar, IFIX e Ibovespa — OK (9s)

```
indicadores_diarios.csv: 2495 -> 2497 linhas (dólar: Banco Central; IFIX e Ibovespa: B3, desde 2017); dias sem valor: {'dolar_ptax_venda (R$)': 0, 'ifix (pontos)': 26, 'ibovespa (pontos)': 26}
últimos dias:
      data  dolar_ptax_venda (R$)  ifix (pontos)  ibovespa (pontos)
11/12/2026                 5.7407        3506.56          165174.38
14/12/2026                 5.7686        3507.25          163550.43
15/12/2026                 5.7868            NaN                NaN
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
focus.csv: 14803 -> 14831 linhas (desde 24/11/2026)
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
titulos_publicos_anbima.csv: 1000 -> 1050 linhas
arquivos da ANBIMA lidos: 1; sem arquivo: 15/12 (404)
juro_real_10_anos.csv: 2474 -> 2475 linhas
NTN-B (juro real, IPCA+) em 14/12/2026:
      data titulo vencimento  taxa_indicativa (% ao ano)     pu (R$)
14/12/2026  NTN-B 15/05/2027                      2.9838 4871.438417
14/12/2026  NTN-B 15/08/2028                      6.8800 4820.978084
14/12/2026  NTN-B 15/05/2029                      7.0869 4709.200018
14/12/2026  NTN-B 15/08/2030                      7.3400 4693.984331
14/12/2026  NTN-B 15/05/2031                      7.4227 4578.441855
14/12/2026  NTN-B 15/08/2032                      7.5200 4569.538499
14/12/2026  NTN-B 15/05/2033                      7.5300 4465.236570
14/12/2026  NTN-B 15/05/2035                      7.5015 4395.216632
14/12/2026  NTN-B 15/05/2037                      7.4073 4356.921186
14/12/2026  NTN-B 15/08/2040                      7.2675 4390.250101
14/12/2026  NTN-B 15/05/2045                      7.2341 4248.979369
14/12/2026  NTN-B 15/08/2050                      7.2478 4245.928569
14/12/2026  NTN-B 15/05/2055                      7.2298 4142.459982
14/12/2026  NTN-B 15/08/2060                      7.2485 4169.184418
```
