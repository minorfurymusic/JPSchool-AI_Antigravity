# Rotina diária — rodada de 24/12/2026 05:10 (horário de Brasília)

Etapas com erro: 4. Saída literal de cada etapa abaixo.

## 1 documentos dos FIIs (FNET) — OK (175s)

```
período 19/12/2026 a 24/12/2026: 296 documentos listados, 296 novos; resultado: {'texto': 156, 'lido': 12}
fnet_documentos_2026-12.csv: 3349 -> 3449 linhas
fnet_rendimentos_2026.csv: 654 -> 656 linhas
textos de PDF guardados: 156 documentos
```

## 2 rendimentos novos na base de preços — OK (0s)

```
planilhas/rendimentos.csv: +1 avisos novos do FNET (data conhecida = dia da entrega; depois das 18h, pregão seguinte)
```

## 3 preços dos FIIs (B3) — OK (5s)

```
tabela ia até 22/12/2026; arquivos da B3 baixados: 1; sem arquivo (feriado ou ainda não publicado): 24/12 (404)
planilhas/tecnico/b3_cotahist_fii_diario.csv: 6710 -> 6992 linhas; ia até 22/12/2026; pregões acrescentados: 23/12; 282 códigos
acrescentados em planilhas/precos_2026.csv: 253 linhas, 1 pregões (23/12), 253 fundos; com negócio: 217
valor patrimonial novo da CVM aplicado: 0 linhas
códigos negociados que não estão na tabela (não acrescentados): ['AFHF11', 'APTO11', 'ARXD11', 'BPMW16', 'BSLT11', 'BTCI11', 'BTHF11', 'BTHI11', 'CPSH11', 'CXTL11', 'DAYM11', 'EDGA11', 'FAMB11', 'FYTO11', 'GARE12', 'GSRF11', 'GZIT11', 'HCTR11', 'HUSC11', 'IBCR11', 'INHF11', 'IVCI11', 'JCCJ11', 'KNUQ11', 'LASC11', 'LMAI11', 'LRDI11', 'LSII11', 'MAGM11', 'MCLO11', 'MCRE11', 'ONDA11', 'PCIP11', 'PLAG11', 'PMLL11', 'PMRL11', 'PQDP11', 'PSEC11', 'RBIC11', 'RBRY11', 'RECD11', 'RSRV11', 'RZLC11', 'RZZR11', 'SMRE11', 'SNEL11', 'SPTW11', 'STAY11', 'TRUE11', 'TRXF11', 'TVRI11', 'VIML11', 'VTOT11', 'VVMR11', 'XLPR11', 'XPML11', 'ZAGH11']
variação de mais de 25% no fechamento (conferir): [('PLRI11', datetime.date(2026, 12, 23), np.float64(5.12), np.float64(6.99))]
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
  File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/site-packages/requests/models.py", line 1116, in json
    return complexjson.loads(self.text, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/json/__init__.py", line 346, in loads
    return _default_decoder.decode(s)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/json/decoder.py", line 338, in decode
    obj, end = self.raw_decode(s, idx=_w(s, 0).end())
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/json/decoder.py", line 356, in raw_decode
    raise JSONDecodeError("Expecting value", s, err.value) from None
json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/atualizar_mercado_cdi.py", line 39, in <module>
    selic = sgs(432, M["data"].max())
            ^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/atualizar_mercado_cdi.py", line 25, in sgs
    d = pd.DataFrame(r.json())
                     ^^^^^^^^
  File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/site-packages/requests/models.py", line 1120, in json
    raise RequestsJSONDecodeError(e.msg, e.doc, e.pos)
requests.exceptions.JSONDecodeError: Expecting value: line 1 column 1 (char 0)

```

## 5 dólar, IFIX e Ibovespa — ERRO (1s)

```
Traceback (most recent call last):
  File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/site-packages/requests/models.py", line 1116, in json
    return complexjson.loads(self.text, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/json/__init__.py", line 346, in loads
    return _default_decoder.decode(s)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/json/decoder.py", line 338, in decode
    obj, end = self.raw_decode(s, idx=_w(s, 0).end())
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/json/decoder.py", line 356, in raw_decode
    raise JSONDecodeError("Expecting value", s, err.value) from None
json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/rotina_diaria.py", line 455, in main
    saida, status = f(), "OK"
                    ^^^
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/rotina_diaria.py", line 332, in etapa_diarios
    s = {"dolar_ptax_venda (R$)": sgs(1, ini), "ifix (pontos)": b3_historico("IFIX", anos),
                                  ^^^^^^^^^^^
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/rotina_diaria.py", line 294, in sgs
    d = pd.DataFrame(r.json())
                     ^^^^^^^^
  File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/site-packages/requests/models.py", line 1120, in json
    raise RequestsJSONDecodeError(e.msg, e.doc, e.pos)
requests.exceptions.JSONDecodeError: Expecting value: line 1 column 1 (char 0)

```

## 6 IPCA e IGP-M — ERRO (1s)

```
Traceback (most recent call last):
  File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/site-packages/requests/models.py", line 1116, in json
    return complexjson.loads(self.text, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/json/__init__.py", line 346, in loads
    return _default_decoder.decode(s)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/json/decoder.py", line 338, in decode
    obj, end = self.raw_decode(s, idx=_w(s, 0).end())
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/json/decoder.py", line 356, in raw_decode
    raise JSONDecodeError("Expecting value", s, err.value) from None
json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/rotina_diaria.py", line 455, in main
    saida, status = f(), "OK"
                    ^^^
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/rotina_diaria.py", line 352, in etapa_mensais
    M = pd.DataFrame({"ipca_mes (%)": sgs(433, ini), "igpm_mes (%)": sgs(189, ini)}).sort_index()
                                      ^^^^^^^^^^^^^
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/rotina_diaria.py", line 294, in sgs
    d = pd.DataFrame(r.json())
                     ^^^^^^^^
  File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/site-packages/requests/models.py", line 1120, in json
    raise RequestsJSONDecodeError(e.msg, e.doc, e.pos)
requests.exceptions.JSONDecodeError: Expecting value: line 1 column 1 (char 0)

```

## 7 Boletim Focus — ERRO (1s)

```
Traceback (most recent call last):
  File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/site-packages/requests/models.py", line 1116, in json
    return complexjson.loads(self.text, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/json/__init__.py", line 346, in loads
    return _default_decoder.decode(s)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/json/decoder.py", line 338, in decode
    obj, end = self.raw_decode(s, idx=_w(s, 0).end())
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/json/decoder.py", line 356, in raw_decode
    raise JSONDecodeError("Expecting value", s, err.value) from None
json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/rotina_diaria.py", line 455, in main
    saida, status = f(), "OK"
                    ^^^
  File "/home/runner/work/JPSchool-AI_Antigravity/JPSchool-AI_Antigravity/estudos/rotina_diaria.py", line 374, in etapa_focus
    v = r.json()["value"]
        ^^^^^^^^
  File "/opt/hostedtoolcache/Python/3.12.16/x64/lib/python3.12/site-packages/requests/models.py", line 1120, in json
    raise RequestsJSONDecodeError(e.msg, e.doc, e.pos)
requests.exceptions.JSONDecodeError: Expecting value: line 1 column 1 (char 0)

```

## 8 juros dos títulos públicos (ANBIMA) — OK (0s)

```
titulos_publicos_anbima.csv: 1350 -> 1400 linhas
arquivos da ANBIMA lidos: 1; sem arquivo: 24/12 (404)
juro_real_10_anos.csv: 2481 -> 2482 linhas
NTN-B (juro real, IPCA+) em 23/12/2026:
      data titulo vencimento  taxa_indicativa (% ao ano)     pu (R$)
23/12/2026  NTN-B 15/05/2027                      2.7209 4891.941772
23/12/2026  NTN-B 15/08/2028                      6.6900 4854.869751
23/12/2026  NTN-B 15/05/2029                      6.8700 4750.893340
23/12/2026  NTN-B 15/08/2030                      7.0596 4754.484362
23/12/2026  NTN-B 15/05/2031                      7.1472 4644.362887
23/12/2026  NTN-B 15/08/2032                      7.3008 4634.151518
23/12/2026  NTN-B 15/05/2033                      7.3128 4533.362860
23/12/2026  NTN-B 15/05/2035                      7.3268 4461.979295
23/12/2026  NTN-B 15/05/2037                      7.3314 4399.827729
23/12/2026  NTN-B 15/08/2040                      7.2603 4412.055447
23/12/2026  NTN-B 15/05/2045                      7.2281 4270.042048
23/12/2026  NTN-B 15/08/2050                      7.2293 4273.162589
23/12/2026  NTN-B 15/05/2055                      7.1929 4178.951070
23/12/2026  NTN-B 15/08/2060                      7.2175 4203.353697
```
