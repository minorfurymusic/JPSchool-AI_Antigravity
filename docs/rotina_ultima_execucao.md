# Rotina diária — rodada de 17/12/2026 04:58 (horário de Brasília)

Etapas com erro: 1. Saída literal de cada etapa abaixo.

## 1 documentos dos FIIs (FNET) — OK (94s)

```
período 13/12/2026 a 17/12/2026: 1358 documentos listados, 1358 novos; resultado: {'lido': 52, 'texto': 127}
fnet_documentos_2026-12.csv: 2797 -> 2900 linhas
fnet_rendimentos_2026.csv: 590 -> 602 linhas
textos de PDF guardados: 127 documentos
```

## 2 rendimentos novos na base de preços — OK (0s)

```
planilhas/rendimentos.csv: +8 avisos novos do FNET (data conhecida = dia da entrega; depois das 18h, pregão seguinte)
```

## 3 preços dos FIIs (B3) — OK (3s)

```
tabela ia até 15/12/2026; arquivos da B3 baixados: 1; sem arquivo (feriado ou ainda não publicado): 17/12 (404)
planilhas/tecnico/b3_cotahist_fii_diario.csv: 5328 -> 5607 linhas; ia até 15/12/2026; pregões acrescentados: 16/12; 279 códigos
acrescentados em planilhas/precos_2026.csv: 253 linhas, 1 pregões (16/12), 253 fundos; com negócio: 220
valor patrimonial novo da CVM aplicado: 0 linhas
códigos negociados que não estão na tabela (não acrescentados): ['AFHF11', 'APTO11', 'ARXD11', 'BSLT11', 'BTCI11', 'BTHF11', 'BTHI11', 'CPSH11', 'DAYM11', 'DVLT11', 'EBTA11', 'EDGA11', 'FAMB11', 'FYTO11', 'GSRF11', 'GZIT11', 'HCTR11', 'HUSC11', 'IBCR11', 'INHF11', 'JCCJ11', 'KNUQ11', 'LASC11', 'LMAI11', 'LRDI11', 'MAGM11', 'MCLO11', 'MCRE11', 'ONDA11', 'PCIP11', 'PLAG11', 'PMLL11', 'PMRL11', 'PQDP11', 'PSEC11', 'RBIC11', 'RBRY11', 'RECD11', 'RTEL16', 'RZLC11', 'RZZR11', 'SEQR11', 'SMRE11', 'SNEL11', 'SPTW11', 'STAY11', 'TRUE11', 'TRXF11', 'TSNC11', 'TVRI11', 'VIML11', 'VTOT11', 'XLPR11', 'XPML11', 'ZAGH11']
variação de mais de 25% no fechamento (conferir): [('DAMA11', datetime.date(2026, 12, 16), np.float64(4.07), np.float64(5.1))]
```

## 4 mercado de fundos e CDI — ERRO (2s)

```
Traceback (most recent call last):
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/rotina_diaria.py", line 455, in main
    saida, status = f(), "OK"
                    ^^^
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/rotina_diaria.py", line 230, in etapa_mercado
    return rodar(["estudos/atualizar_mercado_cdi.py"])
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/rotina_diaria.py", line 84, in rodar
    raise RuntimeError(f"saiu com código {r.returncode}:\n{saida[-3000:]}")
RuntimeError: saiu com código 1:
mercado.csv: +1 dias       data  selic_ano (%)  selic_liquida_ano (%)  indice_mercado  fundos_negociados  mediana_preco_sobre_valor_patrimonial
16/12/2026          13.75                11.3438          1.6023                220                                 0.7563
Traceback (most recent call last):
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/atualizar_mercado_cdi.py", line 61, in <module>
    cdi = sgs(12, C["data"].max() + pd.Timedelta(days=1))
          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/atualizar_mercado_cdi.py", line 24, in sgs
    r.raise_for_status()
  File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/site-packages/requests/models.py", line 1167, in raise_for_status
    raise HTTPError(http_error_msg, response=self)
requests.exceptions.HTTPError: 404 Client Error: Not Found for url: https://api.bcb.gov.br/dados/serie/bcdata.sgs.12/dados?formato=json&dataInicial=16/12/2026

```

## 5 dólar, IFIX e Ibovespa — OK (8s)

```
indicadores_diarios.csv: 2497 -> 2498 linhas (dólar: Banco Central; IFIX e Ibovespa: B3, desde 2017); dias sem valor: {'dolar_ptax_venda (R$)': 0, 'ifix (pontos)': 25, 'ibovespa (pontos)': 25}
últimos dias:
      data  dolar_ptax_venda (R$)  ifix (pontos)  ibovespa (pontos)
14/12/2026                 5.7686        3507.25          163550.43
15/12/2026                 5.7868        3471.20          162465.66
16/12/2026                 5.7691        3453.31          163610.00
```

## 6 IPCA e IGP-M — OK (2s)

```
indicadores_mensais.csv: 119 meses, último 11/2026
    mes  ipca_mes (%)  igpm_mes (%)  ipca_12_meses (%)  igpm_12_meses (%)
10/2026          0.14          1.47               4.63               5.25
11/2026          0.36          1.24               4.82               6.26
```

## 7 Boletim Focus — OK (0s)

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
titulos_publicos_anbima.csv: 1100 -> 1150 linhas
arquivos da ANBIMA lidos: 1; sem arquivo: 17/12 (404)
juro_real_10_anos.csv: 2476 -> 2477 linhas
NTN-B (juro real, IPCA+) em 16/12/2026:
      data titulo vencimento  taxa_indicativa (% ao ano)     pu (R$)
16/12/2026  NTN-B 15/05/2027                      2.9000 4876.862483
16/12/2026  NTN-B 15/08/2028                      6.8949 4825.118915
16/12/2026  NTN-B 15/05/2029                      7.0537 4717.635284
16/12/2026  NTN-B 15/08/2030                      7.2926 4705.947697
16/12/2026  NTN-B 15/05/2031                      7.3640 4593.288751
16/12/2026  NTN-B 15/08/2032                      7.5000 4578.711614
16/12/2026  NTN-B 15/05/2033                      7.5011 4476.666856
16/12/2026  NTN-B 15/05/2035                      7.4758 4407.078034
16/12/2026  NTN-B 15/05/2037                      7.3520 4379.073828
16/12/2026  NTN-B 15/08/2040                      7.1970 4421.358070
16/12/2026  NTN-B 15/05/2045                      7.1900 4272.706724
16/12/2026  NTN-B 15/08/2050                      7.1926 4276.779888
16/12/2026  NTN-B 15/05/2055                      7.1661 4178.961638
16/12/2026  NTN-B 15/08/2060                      7.2019 4197.880291
```
