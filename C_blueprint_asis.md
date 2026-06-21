# Service Blueprint AS-IS — Gestão de Dados do CNJ (Data Lake / Pipeline de Dados)
### Versão final (v3) · Programa Justiça 4.0

> Mapeamento do serviço **como opera atualmente**. Documento ancorado em fonte primária do CNJ
> (atos.cnj.jus.br, datajud-wiki, portal Justiça 4.0) e datado; números são retratos com data, não
> estado vivo. Esta versão é abrangente por escolha — consolida a matriz diagnóstica em vez de
> quebrá-la em blueprints por ator (ver §8 sobre essa decisão e seu gatilho de reversão).

### Convenções

**Proveniência** (separar o que opera do que a norma manda do que se supõe):
- `[OBS]` observado em operação (dado/painel/documentação/notícia institucional do CNJ);
- `[NORMA]` prescrito por normativo, sem evidência observada de execução conforme;
- `[INF]` inferência técnica do autor, sem fonte — hipótese a validar.

**Trajetória** (sistema vivo): `↘` mitigando · `→` estável · `↗` agravando · `◇` novo/indeterminado.

---

## 1. Âncoras quantitativas (datadas; conflito de fontes sinalizado)

`[OBS]` Carga do repositório Codex, por data institucional:

| Data | Processos | Documentos | Fontes de dados | Tribunais integrados |
|---|---:|---:|---:|---:|
| nov/2022 | ~109 mi | — | 146 | 87 |
| jun/2023 | 144 mi | 3,6 bi | 158 | 92 |
| abr/2024 | 266 mi | 7,3 bi | — | — |
| ago/2024 | 285 mi | 12 tri **(?)** | 217 | 93 |

**Avisos:** (a) valor corrente (2025–2026) **vive no Painel de Monitoramento de Implantação do
Codex** (dinâmico) — nenhum número aqui é o estado atual; (b) as fontes do CNJ **conflitam** na
contagem de documentos (7,3 bi em abr/2024 vs "12 trilhões" em ago/2024 — salto implausível, provável
erro de fonte); não usar o número de documentos sem reconciliação. O CNJ descreve o Codex como
**"data lake de informações processuais"** (termo institucional).

**Nota sobre contagens de tribunais** (universos distintos, frequentemente confundidos):
~90–91 tribunais **obrigados a reportar** ao DataJud e expostos como índices da **API Pública**;
93 tribunais e conselhos **integrados ao Codex**; 217 **fontes de dados** (um tribunal tem ≥1 fonte);
e ~14 **sistemas processuais distintos** após a consolidação em curso (era ~36). Os números não são
intercambiáveis.

---

## 2. Tabela Blueprint AS-IS

Linhas = camadas; colunas = 6 etapas. Etapa 2 é **portão de conformidade na recepção** ("o dado pode
entrar?"); Etapa 3 é **transformação para consumo** ("o dado vira o quê?"). A última linha é uma
**camada transversal** (segurança, sigilo e ciclo de vida), que incide em todas as etapas — exigida
pela natureza sigilosa do dado. Células curtas; detalhamento em §3.

| Camada \\ Etapa | **1. Ingestão / Recepção** | **2. Qualificação (portão)** | **3. Processamento / Normalização** | **4. Armazenamento em Camadas** | **5. Disponibilização** | **6. Consumo, Pesquisa e Governança** |
|---|---|---|---|---|---|---|
| **Evidências** | Conversor Codex no tribunal; XML-MTD; serviço REST `[OBS]` | Painéis de Qualidade e de Saneamento; regras do Prêmio CNJ `[OBS]` | TPU; de-para de órgãos (SCA); "texto puro" `[OBS]` | Elastic; Datamart; Base do Painel Estatístico (SIESPJ); repositório Codex `[OBS]` | API Pública `/_search`; painéis (Justiça em Números; temáticos); chave pública na Wiki `[OBS]` | Sinapses; BNP; painéis temáticos; portais de pesquisa; relatórios `[OBS]` |
| **Frontstage** *(ator varia — ver nota)* | Tribunal-fornecedor configura/concede extração `[OBS]` | *(invisível ao consumidor)* | *(invisível)* | *(invisível)* | Pesquisador/dev obtém APIKey e consulta; gestor abre painel `[OBS]` | Pesquisador roda diagnóstico; titular exerce direito LGPD `[NORMA]` |
| **Linha de frente** | TI do tribunal opera envio; suporte CNJ (sistema de demandas) `[OBS]` | GPJ valida/confere remessa `[NORMA]`; DPJ devolve diagnóstico `[OBS]` | Equipe técnica do CNJ acompanha conversão `[INF]` | Engenharia/DBA do CNJ `[INF]` | DPJ libera acesso e publica chave; Wiki/documentação `[OBS]` | DPJ/RPJ coordenam pesquisa; Encarregado atende titular `[NORMA]` |
| **Backstage** | Conversor "entende" o sistema de origem; OCR imagem→texto; transmissão `[OBS]` | Análise de higidez na recepção `[OBS]`; saneamento é dever do **tribunal** `[NORMA]` | Normalização p/ texto puro `[OBS]`; de-para/agregação p/ datamart e painéis `[INF]` | Elastic mantém XML; um índice por tribunal; **monitoração via painéis de implantação** `[OBS]` | Indexação por tribunal; resguardo de sigilosos/partes; sem inteiro teor; sem SLA garantido `[OBS]` | Geração de datasets p/ IA `[OBS]`; fluxo de compartilhamento c/ manifestação do Encarregado + DTIC `[NORMA]` |
| **Sistemas de suporte / normativos** | Codex (Res. 446/22); MTD/MNI 2.2.2; Res. 331/20 `[OBS]` | Prêmio CNJ Qualidade; Res. 331/20; Res. 462/22 `[OBS]` | TPU (Res. 46/07); SCA Corporativo `[OBS]` | Elasticsearch; Datamart; SIESPJ (Res. 76/09, 326/20) `[OBS]` | Elasticsearch API; Portaria 160/20 e 119/21; PDPJ-Br (Res. 335/20) `[OBS]` | Res. 647/25 e Port. 369/25 (LGPD/controlador); Res. 332/20 (IA); Res. 334/20 (Comitê Consultivo); LGPD; CF 5º LX/LXXIX `[OBS]`/`[NORMA]` |
| **Transversal: Segurança, Sigilo e Ciclo de Vida** | Replicação de níveis de sigilo desde a origem `[OBS]` | — | — | Trilhas de auditoria de acesso (quem acessou o quê) `[OBS]` | Auth por APIKey (chave pública rotativa); resguardo de partes `[OBS]` | Temporalidade/retenção e revisão bienal; RIPD; análise de risco `[NORMA]` (Port. 369/25, art. 6º); ENSEC-PJ (Res. 396/21) `[NORMA]` |

> **Nota de ator (limitação estrutural assumida):** a raia frontstage serve a quatro personas
> incompatíveis — tribunal-fornecedor, pesquisador/dev, gestor/magistrado e titular de dados — por
> isso parte das células fica vazia. É consequência de manter a **matriz diagnóstica** em vez de
> quebrar em blueprints por ator. Ver §8.

---

## 3. Detalhamento por etapa

### Etapa 1 — Ingestão / Recepção
`[OBS]` Dois caminhos coexistem, em transição já avançada (`↘`): o envio clássico do DataJud — o
tribunal extrai e transmite **XML conforme o MTD** (Modelo de Transmissão de Dados, sobre o MNI
2.2.2; definido pelo DPJ via art. 4º da Res. 331/2020) por serviço REST — e o **Codex** (Res.
446/2022), que instala um microsserviço **Conversor** por tribunal, lendo dados estruturados **e**
inteiro teor (com OCR), normalizando para "texto puro" para IA. `[NORMA]` Após qualificação/higidez
via Codex, o tribunal é desonerado do MTD (art. 7º, Res. 446). `[OBS]` Vários tribunais já estão
100% integrados (TJRO foi o primeiro, abr/2024), tornando a coexistência um estado terminal de
migração, não permanente.

### Etapa 2 — Qualificação na Recepção (portão de conformidade)
`[OBS]` Há análise de higidez na recepção via Codex. `[NORMA]` O **saneamento** cabe ao **tribunal
de origem** (Res. 446, art. 2º §2º: consonância com TPU, assuntos, movimentos, órgãos) e a
**validação/conferência da remessa** ao GPJ do tribunal (Res. 462, art. 7º, VII). Que a norma
atribua isso ao tribunal é fato; que os tribunais *de fato* saneiem com qualidade uniforme **não é
observado** — e o Prêmio CNJ de Qualidade existe porque não é uniforme (impõe pisos de 95% de classe
e de assunto válidos nas TPUs e de-para de órgãos ≥95%).

### Etapa 3 — Processamento e Normalização (transformação para consumo)
`[OBS]` Normalização para texto puro; OCR e extração de inteiro teor. `[INF]` De-para de TPU/órgãos e
agregações que alimentam Datamart e painéis; a modelagem do Datamart ("organizado por situações")
tem fonte fraca e fica como inferência.

### Etapa 4 — Armazenamento em Camadas
`[OBS]` Coexistem **Elastic** (recebe e mantém o XML; um índice por tribunal), **Datamart** (base
intermediária) e a **Base do Painel de Estatísticas** (SIESPJ — instituído pela Res. 76/2009,
supervisionado pela CPGEEO conforme art. 9º da Res. 326/2020); em paralelo, o **repositório Codex**
(metadados + inteiro teor) como data lake para IA. A **observabilidade operante** hoje é a
monitoração de *implantação* (Painéis de Implantação do Codex e de Prontidão) e as **trilhas de
auditoria de acesso** do Codex; métricas de *operação do pipeline* (SLA, falha de job, freshness por
tribunal) não são públicas (ver FP-6.3). `[INF]` Infra de nuvem e parâmetros de retenção física não
detalhados em fonte pública.

### Etapa 5 — Disponibilização
`[OBS]` A **API Pública** é um endpoint **Elasticsearch por tribunal**
(`api-publica.datajud.cnj.jus.br/api_publica_{tribunal}/_search`): POST com Query DSL, auth por
APIKey (chave pública rotativa do DPJ), teto de 10.000 registros/consulta com paginação
`search_after`, expondo **metadados e movimentações, não o inteiro teor** (critérios da Portaria
160/2020; CPF/CNPJ não indexável; resguardo de sigilosos e de partes). Está **operacional** (o rótulo
"Beta" era de 2023; a documentação de 2025–2026 a trata como serviço estável), porém **sem SLA
garantido, sem tempo real e sem webhooks** — limitações reconhecidas para uso histórico/jurimetria.
Em paralelo: painéis públicos e fornecimento de **datasets para IA** (acesso local e por API) a
tribunais e universidades.

### Etapa 6 — Consumo, Pesquisa e Governança
**Consumidores terminais** `[OBS]`: a **Plataforma Sinapses** recebe os modelos de IA treinados sobre
datasets do Codex; **universidades parceiras** (UnB, UFG, UFRN, Unifor) treinam modelos com dados
públicos; o **BNP — Banco Nacional de Precedentes** (Res. 444/2022) e **painéis temáticos extraídos
diretamente do Codex** (ex.: Enchentes do RS, Mapa Nacional do Tribunal do Júri) consomem a mesma
base; pesquisadores/devs via API; gestores via Justiça em Números. A RPJ/GPJ (Res. 462) usa o DataJud
como fonte primária de pesquisa.

**Governança LGPD (norma vigente):** `[OBS]` a **Res. 647/2025** (26/09/2025) e a **Portaria
369/2025** (20/10/2025) definem o CNJ como **Controlador** dos dados pessoais tratados no âmbito de
suas atribuições — uma **controladoria em camadas por domínio**: o CNJ controla o tratamento dentro
de suas competências, "sem prejuízo da atribuição dos tribunais em relação aos dados por eles
custodiados" (a Portaria admite ainda controlador conjunto e operador). O atendimento ao titular
passa por **Encarregado (DPO) + CGLGPD**, prazo de 15 dias (prorrogável); pedidos de compartilhamento
são instruídos com manifestação do Encarregado e do DTIC. O **Comitê Consultivo de Dados Abertos e
Proteção de Dados** (Res. 334/2020) é ouvido em controvérsias. A tensão publicidade↔sigilo ancora-se
na **CF art. 5º, LX e LXXIX** e nas **ADIs 4414 e 4638 do STF** (segredo de justiça abstrato é
inconstitucional; transparência é a regra). O **ciclo de vida** é normatizado pela Portaria 369/2025,
art. 6º: dados mapeados/inventariados, trilhas de auditoria, **eliminação ao término conforme tabelas
de temporalidade**, **revisão bienal** e RIPD quando cabível.

---

## 4. Fail Points e Gargalos (mecanismo · proveniência · trajetória)

| ID | Etapa | Fail point (mecanismo) | Proveniência | Trajetória |
|---|---|---|---|---|
| FP-1.1 | 1 | Heterogeneidade exige um Conversor por **sistema processual** (~14–36 distintos); custo de manutenção por tipo de sistema | `[OBS]` | `↘` consolidação 36→14 (PJe prioritário) |
| FP-1.2 | 1 | Dois pipelines (MTD-XML vs Codex) coexistindo; reconciliação transitória | `[OBS]` | `↘` desoneração pós-higidez; tribunais a 100% |
| FP-1.3 | 1 | Latência origem→repositório, **dependente do caminho** (estatístico clássico ~30 dias vs Codex tempo real p/ tribunal integrado) | `[OBS]` | `↘` Codex anuncia tempo real |
| FP-2.1 | 2 | Saneamento descentralizado no tribunal → qualidade função da maturidade de ~90 órgãos | `[NORMA]` (dever) + `[OBS]` (heterogeneidade) | `→` |
| FP-2.2 | 2 | Conformidade de TPU baixa o bastante p/ virar meta premiada (pisos de 95%) | `[OBS]` (a meta); que piso alto = dor real é `[INF]` | `↘` pressão do Prêmio |
| FP-2.3 | 2 | Drift de versão de TPU entre tribunais | `[OBS]` (obrigação Res. 462) | `→` |
| FP-3.1 | 3 | Erro de OCR/extração propaga para modelos de IA a jusante | `[INF]` | `→` |
| FP-3.2 | 3 | Modelagem do Datamart é caixa-preta (linhagem não auditável externamente) | `[INF]` | `→` |
| FP-4.1 | 4 | Replicação de sigilo em múltiplas camadas (Elastic/Datamart/painel/API); divergência = vazamento | `[OBS]` (replicação) / `[INF]` (risco) | `→` |
| FP-4.2 | 4 | Duplicação e linhagem entre Elastic, Datamart e Painel sem linhagem pública | `[INF]` | `→` |
| FP-5.1 | 5 | Teto de 10k e ausência de inteiro teor na API → extração em massa cara; NLP de peças exige outra via | `[OBS]` | `→` |
| FP-5.2 | 5 | Reidentificação por cruzamento (nome de parte + classe + órgão + data) contra fontes externas, apesar de CPF não indexável | `[OBS]` (mecânica) / `[INF]` (viabilidade) | `→` |
| FP-5.3 | 5 | Sem SLA garantido, sem tempo real, sem webhooks; chave pública compartilhada e rotativa | `[OBS]` | `◇` limitação estrutural conhecida (não-Beta) |
| FP-6.1 | 6 | Qualidade na origem propaga para a pesquisa (DataJud é fonte primária) | `[OBS]` | herda FP-2.x |
| FP-6.2 | 6 | Direito do titular (LGPD art. 18) sobre base massiva e majoritariamente pública; controladoria em camadas pode gerar atrito de competência CNJ↔tribunal | `[NORMA]` (fluxo prescrito Res. 647/25 + Port. 369/25); operação não observada | `◇` norma nova (set–out/2025), implementação incipiente |
| FP-6.3 | 6 | Observabilidade do **pipeline** (SLA, falha de job, MTTR, freshness por tribunal) não consolidada publicamente — painéis cobrem *implantação*, não *operação* | `[OBS]` | `→` |

---

## 5. Normativos aplicáveis (com incidência)

| Norma | Incidência | Proveniência |
|---|---|---|
| **Res. 331/2020** | DataJud (fonte primária do SIESPJ); base do MTD (art. 4º) — Et. 1, 2, 4 | `[OBS]` |
| **Res. 446/2022** | Codex (extração oficial); desoneração MTD (art. 7º); saneamento no tribunal (art. 2º §2º) — Et. 1–4 | `[OBS]`/`[NORMA]` |
| **Res. 462/2022** | RPJ/GPJ; validação de remessa (art. 7º VII); DataJud como fonte de pesquisa — Et. 2, 6 | `[OBS]`/`[NORMA]` |
| **Res. 332/2020** | Ética/governança de IA — consumo Sinapses — Et. 3, 6 | `[NORMA]` |
| **Res. 334/2020** | Comitê Consultivo de Dados Abertos e Proteção de Dados (ouvido em controvérsias) — Et. 6 | `[OBS]` |
| **Res. 46/2007** | TPU (classes/assuntos/movimentos) — Et. 2, 3 | `[OBS]` |
| **Res. 76/2009 + Res. 326/2020** | Institui o SIESPJ; CPGEEO supervisiona (art. 9º) — Et. 4, 6 | `[OBS]` |
| **Res. 335/2020** | PDPJ-Br; PJe prioritário — Et. 1, 5 | `[OBS]` |
| **Res. 444/2022** | BNP (consumidor terminal) — Et. 6 | `[OBS]` |
| **Res. 396/2021 (ENSEC-PJ)** | Segurança cibernética do Judiciário — camada transversal | `[NORMA]` |
| **Res. 647/2025** | Tratamento/compartilhamento de dados sob custódia do CNJ; CNJ controlador (art. 5º) — Et. 6 + transversal | `[OBS]`/`[NORMA]` |
| **Portaria 369/2025** | Diretrizes internas de proteção de dados do CNJ; controlador/operador (art. 13); CGLGPD; retenção/temporalidade e revisão bienal (art. 6º) — Et. 6 + transversal | `[OBS]`/`[NORMA]` |
| **Portaria 160/2020 + 119/2021** | Critérios da API Pública e da API de download do Painel — Et. 5 | `[OBS]` |
| **LGPD (13.709/2018)** | Tratamento e direitos do titular — Et. 1, 4, 5, 6 + transversal | `[NORMA]` |
| **CF/88 art. 5º LX e LXXIX + ADIs 4414/4638** | Publicidade ressalvado sigilo; direito à proteção de dados; vedação a segredo abstrato — Et. 5, 6 | `[OBS]` |

---

## 6. Atores por etapa

| Etapa | Atores | Papel | Proveniência |
|---|---|---|---|
| 1 | Tribunais (fonte); TI do tribunal; CNJ/Codex; GTs setoriais (GT-DataJudJT) | Extração e transmissão; operação do Conversor | `[OBS]` |
| 2 | GPJ do tribunal; DPJ/CNJ; unidade técnica de estatística/ciência de dados | Validar/conferir; sanear; diagnosticar qualidade | `[NORMA]`/`[OBS]` |
| 3 | Equipe técnica do CNJ; Codex (Conversor) | Normalização, texto puro, de-para, agregação | `[OBS]`/`[INF]` |
| 4 | Engenharia/DBA do CNJ; DTIC | Operar Elastic/Datamart/Painel; monitorar; auditar | `[INF]`/`[OBS]` |
| 5 | DPJ (chave/acesso); pesquisadores/devs; gestores | Liberar acesso; consumir API/painéis | `[OBS]` |
| 6 | **CNJ (Controlador)**; Encarregado/DPO; CGLGPD; Comitê Consultivo (Res. 334); DPJ/CPGEEO; RPJ/GPJ; Sinapses; universidades; ANPD (externo) | Governar LGPD/IA; atender titular; produzir pesquisa e modelos | `[OBS]`/`[NORMA]` |
| Transversal | DTIC; Encarregado; equipe de Segurança da Informação (ENSEC-PJ) | Sigilo, auth, auditoria, retenção/temporalidade, RIPD | `[OBS]`/`[NORMA]` |

---

## 7. Síntese dos gargalos por severidade (para a Parte C)

1. **Qualidade na origem (FP-2.x)** — raiz da maioria dos problemas a jusante; descentralizada,
   mitigando sob pressão do Prêmio mas ainda heterogênea.
2. **Governança LGPD recém-normatizada e não observada em operação (FP-6.2)** — Res. 647/2025 e
   Portaria 369/2025 são de set–out/2025; o fluxo de direito do titular existe no papel, falta
   evidência de execução.
3. **Tensão publicidade↔sigilo no nível da consulta (FP-5.2 / FP-4.1)** — superfície de
   reidentificação e risco de divergência de sigilo entre camadas.
4. **Observabilidade do pipeline (FP-6.3)** — sem métricas operacionais públicas, o próprio AS-IS
   tem um ponto cego permanente.
5. **Limitações estruturais da API (FP-5.1 / FP-5.3)** — teto de 10k, sem inteiro teor, sem SLA;
   inviabiliza classes de uso (NLP de peças, monitoramento de prazo).

---

## 8. Limitações assumidas e gatilho de troca de instrumento

1. **Este é uma matriz diagnóstica, não um blueprint canônico.** Faltam ator primário único, eixo
   temporal explícito e as três linhas de serviço (interação, visibilidade, interação interna).
   Mantido assim por decisão — o entregável esperado é a matriz. **Gatilho de reversão:** se a Parte
   C exigir localizar handoffs e fronteiras de visibilidade por jornada, esta matriz não serve; aí
   quebra-se em 4 blueprints por ator, começando pelo do pesquisador/dev (o mais auditável de ponta
   a ponta, pois toda a jornada passa pela API pública observável de fora).
2. **Números são retrato datado.** Estado corrente no Painel de Monitoramento do Codex; conflito de
   contagem de documentos não reconciliado.
3. **`[INF]`/`[NORMA]` remanescentes a fechar em campo:** modelagem do Datamart; infra/retenção
   física; operação real do fluxo de direito do titular sob a Res. 647/2025 e a Portaria 369/2025;
   e a verificação de que os deveres de saneamento e validação (`[NORMA]`) ocorrem na prática.

---

### Changelog v1 → v3 (rastreabilidade)
- **v1→v2:** stack real (Elasticsearch/Codex/MTD); proveniência; números datados; trajetória;
  consumidores terminais; controladoria LGPD.
- **v2→v3:** reinserida Res. 334/2020 (Comitê Consultivo); adicionada camada transversal de
  Segurança/Sigilo/Ciclo de Vida (ENSEC-PJ Res. 396/2021; retenção via Portaria 369/2025 art. 6º);
  legenda de trajetória com 4º estado `◇`; FP-1.1 corrigido (sistemas, não fontes); SIESPJ ancorado
  (Res. 76/2009, 326/2020); Portaria 369/2025 e Res. 647/2025 pinadas por número e data; nota de
  contagens de tribunais; "co-controladoria" precisada para "controladoria em camadas por domínio";
  status Beta da API atualizado para operacional; observabilidade modelada como backstage.

---
*Fontes primárias: atos.cnj.jus.br (Res. 331/20, 332/20, 334/20, 396/21, 444/22, 446/22, 462/22, 647/25; Portaria 369/25); datajud-wiki.cnj.jus.br (API Pública, MTD, Acesso); portal CNJ/Justiça 4.0 (Codex, Sinapses, painéis, números de implantação); regulamentos do Prêmio CNJ de Qualidade; UNDP Brasil. Números de carga datados (2022–2024); estado corrente sujeito ao Painel de Monitoramento. Itens `[INF]`/`[NORMA]` pendentes de verificação operacional em campo.*