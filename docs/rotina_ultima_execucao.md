# Rotina diária — rodada de 12/12/2026 13:23 (horário de Brasília)

Etapas com erro: 3. Saída literal de cada etapa abaixo.

## 1 documentos dos FIIs (FNET) — OK (160s)

```
período 08/12/2026 a 12/12/2026: 879 documentos listados, 879 novos; resultado: {'texto': 211, 'lido': 60}
fnet_documentos_2026-12.csv: 1146 -> 1542 linhas
fnet_rendimentos_2026.csv: 512 -> 539 linhas
textos de PDF guardados: 211 documentos
```

## 2 rendimentos novos na base de preços — OK (0s)

```
planilhas/rendimentos.csv: +17 avisos novos do FNET (data conhecida = dia da entrega; depois das 18h, pregão seguinte)
```

## 3 preços dos FIIs (B3) — OK (4s)

```
tabela ia até 10/12/2026; arquivos da B3 baixados: 1; sem arquivo (feriado ou ainda não publicado): nenhum
planilhas/tecnico/b3_cotahist_fii_diario.csv: 4494 -> 4773 linhas; ia até 10/12/2026; pregões acrescentados: 11/12; 279 códigos
acrescentados em planilhas/precos_2026.csv: 253 linhas, 1 pregões (11/12), 253 fundos; com negócio: 220
valor patrimonial novo da CVM aplicado: 0 linhas
códigos negociados que não estão na tabela (não acrescentados): ['AFHF11', 'APTO11', 'ARXD11', 'BSLT11', 'BTCI11', 'BTHF11', 'BTHI11', 'CPSH11', 'DAYM11', 'EDGA11', 'FAMB11', 'FYTO11', 'GATT11', 'GSRF11', 'GZIT11', 'HCTR11', 'HUSC11', 'IBCR11', 'INHF11', 'JCCJ11', 'KNUQ11', 'LASC11', 'LMAI11', 'MAGM11', 'MCLO11', 'MCRE11', 'ONDA11', 'PCIP11', 'PLAG11', 'PMLL11', 'PMRL11', 'PQDP11', 'PSEC11', 'RBIC11', 'RBRY11', 'RECD11', 'RRES11', 'RTEL16', 'RZLC11', 'RZZR11', 'SEQR11', 'SMRE11', 'SNEL11', 'SPTW11', 'TRUE11', 'TRXF11', 'TVRI11', 'VIML11', 'VTOT11', 'VVMR11', 'XPML11', 'ZAGH11']
variação de mais de 25% no fechamento (conferir): []
```

## 4 mercado de fundos e CDI — ERRO (1s)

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
Traceback (most recent call last):
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/atualizar_mercado_cdi.py", line 39, in <module>
    selic = sgs(432, M["data"].max())
            ^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/atualizar_mercado_cdi.py", line 24, in sgs
    r.raise_for_status()
  File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/site-packages/requests/models.py", line 1167, in raise_for_status
    raise HTTPError(http_error_msg, response=self)
requests.exceptions.HTTPError: 503 Server Error: Service Unavailable for url: https://api.bcb.gov.br/dados/serie/bcdata.sgs.432/dados?formato=json&dataInicial=10/12/2026

```

## 5 dólar, IFIX e Ibovespa — ERRO (1s)

```
Traceback (most recent call last):
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/rotina_diaria.py", line 455, in main
    saida, status = f(), "OK"
                    ^^^
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/rotina_diaria.py", line 332, in etapa_diarios
    s = {"dolar_ptax_venda (R$)": sgs(1, ini), "ifix (pontos)": b3_historico("IFIX", anos),
                                  ^^^^^^^^^^^
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/rotina_diaria.py", line 292, in sgs
    r = get(f"https://api.bcb.gov.br/dados/serie/bcdata.sgs.{serie}/dados?formato=json&dataInicial={ini:%d/%m/%Y}"
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/rotina_diaria.py", line 55, in get
    r.raise_for_status()
  File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/site-packages/requests/models.py", line 1167, in raise_for_status
    raise HTTPError(http_error_msg, response=self)
requests.exceptions.HTTPError: 503 Server Error: Service Unavailable for url: https://api.bcb.gov.br/dados/serie/bcdata.sgs.1/dados?formato=json&dataInicial=01/12/2026&dataFinal=12/12/2026

```

## 6 IPCA e IGP-M — ERRO (1s)

```
Traceback (most recent call last):
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/rotina_diaria.py", line 455, in main
    saida, status = f(), "OK"
                    ^^^
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/rotina_diaria.py", line 352, in etapa_mensais
    M = pd.DataFrame({"ipca_mes (%)": sgs(433, ini), "igpm_mes (%)": sgs(189, ini)}).sort_index()
                                      ^^^^^^^^^^^^^
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/rotina_diaria.py", line 292, in sgs
    r = get(f"https://api.bcb.gov.br/dados/serie/bcdata.sgs.{serie}/dados?formato=json&dataInicial={ini:%d/%m/%Y}"
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/rotina_diaria.py", line 55, in get
    r.raise_for_status()
  File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/site-packages/requests/models.py", line 1167, in raise_for_status
    raise HTTPError(http_error_msg, response=self)
requests.exceptions.HTTPError: 503 Server Error: Service Unavailable for url: https://api.bcb.gov.br/dados/serie/bcdata.sgs.433/dados?formato=json&dataInicial=01/01/2015&dataFinal=12/12/2026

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
titulos_publicos_anbima.csv: 950 -> 1000 linhas
arquivos da ANBIMA lidos: 1; sem arquivo: nenhum
juro_real_10_anos.csv: 2473 -> 2474 linhas
NTN-B (juro real, IPCA+) em 11/12/2026:
      data titulo vencimento  taxa_indicativa (% ao ano)     pu (R$)
11/12/2026  NTN-B 15/05/2027                      3.1160 4867.393365
11/12/2026  NTN-B 15/08/2028                      6.9832 4811.488035
11/12/2026  NTN-B 15/05/2029                      7.1319 4702.612704
11/12/2026  NTN-B 15/08/2030                      7.3798 4686.164326
11/12/2026  NTN-B 15/05/2031                      7.4700 4568.497373
11/12/2026  NTN-B 15/08/2032                      7.5400 4563.373716
11/12/2026  NTN-B 15/05/2033                      7.5553 4457.553426
11/12/2026  NTN-B 15/05/2035                      7.5073 4391.601896
11/12/2026  NTN-B 15/05/2037                      7.4090 4354.371580
11/12/2026  NTN-B 15/08/2040                      7.2800 4383.609948
11/12/2026  NTN-B 15/05/2045                      7.2465 4241.708573
11/12/2026  NTN-B 15/08/2050                      7.2600 4238.246513
11/12/2026  NTN-B 15/05/2055                      7.2400 4135.495629
11/12/2026  NTN-B 15/08/2060                      7.2600 4161.377283
```
