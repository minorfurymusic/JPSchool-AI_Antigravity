# Rotina diária — rodada de 02/01/2027 05:44 (horário de Brasília)

Etapas com erro: 1. Saída literal de cada etapa abaixo.

## 1 documentos dos FIIs (FNET) — OK (215s)

```
período 28/12/2026 a 02/01/2027: 722 documentos listados, 722 novos; resultado: {'texto': 320, 'lido': 226}
fnet_documentos_2026-12.csv: 4201 -> 4201 linhas
fnet_rendimentos_2026.csv: 918 -> 918 linhas
textos de PDF guardados: 320 documentos
```

## 2 rendimentos novos na base de preços — OK (0s)

```
nada novo: os 696 avisos do FNET já estão em planilhas/rendimentos.csv
```

## 3 preços dos FIIs (B3) — OK (1s)

```
tabela ia até 30/12/2026; arquivos da B3 baixados: 0; sem arquivo (feriado ou ainda não publicado): 31/12 (404), 01/01 (404)
```

## 4 mercado de fundos e CDI — OK (0s)

```
nada novo: mercado.csv já vai até 30/12/2026 (preços até 30/12/2026)
```

## 5 dólar, IFIX e Ibovespa — ERRO (1s)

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
arquivos da ANBIMA lidos: 0; sem arquivo: 01/01 (404)
```
