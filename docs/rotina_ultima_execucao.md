# Rotina diária — rodada de 01/01/2027 06:10 (horário de Brasília)

Etapas com erro: 1. Saída literal de cada etapa abaixo.

## 1 documentos dos FIIs (FNET) — OK (198s)

```
período 27/12/2026 a 01/01/2027: 722 documentos listados, 722 novos; resultado: {'texto': 320, 'lido': 226}
fnet_documentos_2026-12.csv: 4168 -> 4201 linhas
fnet_rendimentos_2026.csv: 917 -> 918 linhas
textos de PDF guardados: 320 documentos
```

## 2 rendimentos novos na base de preços — OK (0s)

```
nada novo: os 696 avisos do FNET já estão em planilhas/rendimentos.csv
```

## 3 preços dos FIIs (B3) — OK (0s)

```
tabela ia até 30/12/2026; arquivos da B3 baixados: 0; sem arquivo (feriado ou ainda não publicado): 31/12 (404), 01/01 (404)
```

## 4 mercado de fundos e CDI — OK (0s)

```
nada novo: mercado.csv já vai até 30/12/2026 (preços até 30/12/2026)
```

## 5 dólar, IFIX e Ibovespa — ERRO (0s)

```
Traceback (most recent call last):
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/rotina_diaria.py", line 455, in main
    saida, status = f(), "OK"
                    ^^^
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/rotina_diaria.py", line 332, in etapa_diarios
    s = {"dolar_ptax_venda (R$)": sgs(1, ini), "ifix (pontos)": b3_historico("IFIX", anos),
                                                                ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/rotina_diaria.py", line 306, in b3_historico
    j = get(f"https://sistemaswebb3-listados.b3.com.br/indexStatisticsProxy/IndexCall/GetPortfolioDay/{q}").json()
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/rotina_diaria.py", line 55, in get
    r.raise_for_status()
  File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/site-packages/requests/models.py", line 1167, in raise_for_status
    raise HTTPError(http_error_msg, response=self)
requests.exceptions.HTTPError: 403 Client Error: Forbidden for url: https://sistemaswebb3-listados.b3.com.br/indexStatisticsProxy/IndexCall/GetPortfolioDay/eyJpbmRleCI6IklGSVgiLCJsYW5ndWFnZSI6InB0LWJyIiwieWVhciI6IjIwMTcifQ==

```

## 6 IPCA e IGP-M — OK (1s)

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
titulos_publicos_anbima.csv: 1600 -> 1650 linhas
arquivos da ANBIMA lidos: 1; sem arquivo: 01/01 (404)
juro_real_10_anos.csv: 2486 -> 2487 linhas
NTN-B (juro real, IPCA+) em 31/12/2026:
      data titulo vencimento  taxa_indicativa (% ao ano)     pu (R$)
31/12/2026  NTN-B 15/05/2027                      2.5308 4905.399861
31/12/2026  NTN-B 15/08/2028                      6.5905 4875.550426
31/12/2026  NTN-B 15/05/2029                      6.8126 4770.134991
31/12/2026  NTN-B 15/08/2030                      6.9705 4781.006378
31/12/2026  NTN-B 15/05/2031                      7.0901 4667.426584
31/12/2026  NTN-B 15/08/2032                      7.2777 4652.487441
31/12/2026  NTN-B 15/05/2033                      7.3297 4542.917703
31/12/2026  NTN-B 15/05/2035                      7.3739 4462.293455
31/12/2026  NTN-B 15/05/2037                      7.3860 4395.670746
31/12/2026  NTN-B 15/08/2040                      7.3396 4395.656322
31/12/2026  NTN-B 15/05/2045                      7.2900 4255.939038
31/12/2026  NTN-B 15/08/2050                      7.2703 4266.291138
31/12/2026  NTN-B 15/05/2055                      7.2072 4183.964780
31/12/2026  NTN-B 15/08/2060                      7.2552 4196.153620
```
