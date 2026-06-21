# Service Blueprint AS-IS — Gestão de Dados do CNJ (Data Lake / Pipeline de Dados) — v2

> **Versão 2.** Mantém o formato de matriz (camadas × etapas) exigido pelo meta-prompt, mas o
> upgrade desta versão é **epistêmico**, não volumétrico — atende às correções da auditoria do v1.
> Mudanças centrais: (1) proveniência em três níveis; (2) números datados com conflito de fontes
> explícito; (3) vetor de trajetória por fail point; (4) consumidores terminais nomeados;
> (5) controladoria LGPD resolvida em norma vigente.

### Legenda de proveniência (a correção mais importante sobre o v1)

O marcador único `[OBS]` do v1 misturava "a regra existe" com "a prática ocorre". Agora são três:

- `[OBS]` — **observado em operação**: confirmado por dado público, painel, documentação técnica ou notícia institucional do CNJ sobre o que de fato acontece.
- `[NORMA]` — **prescrito por normativo**: a regra está na resolução/lei, mas **não há evidência observada** de que opere conforme prescrito. É dever-ser, não é-é.
- `[INF]` — **inferência técnica**: dedução plausível do autor, sem fonte. Hipótese a validar.

A distinção `[OBS]` vs `[NORMA]` é o coração de um AS-IS honesto: confundir as duas é descrever o
sistema projetado como se fosse o operante.

### Trajetória (sistema vivo, não foto)

O ecossistema muda rápido. Cada fail point recebe um vetor: `↘` mitigando · `→` estável · `↗` agravando.

---

## 1. Âncoras quantitativas — datadas e com conflito de fontes sinalizado

`[OBS]` Série histórica de carga do Codex (repositório central), conforme números institucionais do CNJ/Justiça 4.0:

| Data | Processos | Documentos | Fontes de dados | Tribunais |
|---|---:|---:|---:|---:|
| nov/2022 | ~109 mi | — | 146 | 87 |
| jun/2023 | 144 mi | 3,6 bi | 158 | 92 |
| abr/2024 | 266,3 mi | 7,3 bi | — | — |
| ago/2024 | 285 mi | **12 tri (?)** | 217 | 93 |

**Avisos obrigatórios:** (a) o valor corrente (2025–2026) **não está fixado aqui** — vive no
*Painel de Monitoramento de Implantação do Codex*, dinâmico; qualquer número neste documento é um
retrato datado, não o estado atual. (b) As próprias fontes do CNJ **conflitam**: 7,3 bilhões de
documentos em abr/2024 contra "12 trilhões" em ago/2024 — salto implausível em 4 meses, quase
certamente erro de fonte ou mudança de critério de contagem. Não tratar o número de documentos
como confiável sem reconciliação na fonte primária (Painel). O Codex cobre hoje **91–93 tribunais**
(~99–100% do Judiciário). `[OBS]`

O próprio CNJ descreve o Codex como **"data lake de informações processuais"** — o termo é
institucional, não rótulo do autor. `[OBS]`

---

## 2. Tabela Blueprint AS-IS (matriz enxuta; detalhamento em prosa na seção 3)

Células propositadamente curtas para legibilidade; cada etapa é destrinchada na seção seguinte.
Etapas redesenhadas para eliminar a sobreposição 2↔3 apontada na auditoria: **Etapa 2 = portão de
conformidade na recepção** (o dado *pode entrar?*); **Etapa 3 = transformação para consumo** (o dado
que entrou *vira o quê?*).

| Camada \\ Etapa | **1. Ingestão / Recepção** | **2. Qualificação na Recepção** | **3. Processamento e Normalização** | **4. Armazenamento em Camadas** | **5. Disponibilização** | **6. Consumo, Pesquisa e Governança** |
|---|---|---|---|---|---|---|
| **Evidências** | Conversor Codex no tribunal; XML-MTD; serviço REST `[OBS]` | Painel de Qualidade; Painel de Saneamento; regras do Prêmio CNJ `[OBS]` | TPU; tabela de-para de órgãos (SCA); "texto puro" `[OBS]` | Elastic; Datamart; Base do Painel Estatístico; repositório Codex `[OBS]` | API Pública `/_search`; painéis (Justiça em Números etc.); chave pública na Wiki `[OBS]` | Sinapses; BNP; painéis temáticos; portais de pesquisa `[OBS]` |
| **Frontstage** (ator varia — ver nota) | Tribunal-fornecedor configura/concede extração `[OBS]` | *(invisível ao consumidor)* | *(invisível)* | *(invisível)* | Pesquisador/dev obtém APIKey e consulta; gestor abre painel `[OBS]` | Pesquisador roda diagnóstico; titular pede direito LGPD `[NORMA]` |
| **Linha de frente** | TI do tribunal opera envio; suporte CNJ via sistema de demandas `[OBS]` | GPJ valida/confere remessa `[NORMA]`; DPJ devolve diagnóstico `[OBS]` | Equipe técnica CNJ acompanha conversão `[INF]` | DBA/engenharia CNJ `[INF]` | DPJ libera acesso; Wiki/documentação `[OBS]` | DPJ/RPJ coordenam pesquisa; Encarregado atende titular `[NORMA]` |
| **Backstage** | Conversor "entende" o sistema de origem; OCR imagem→texto; transmissão `[OBS]` | Análise de higidez na recepção `[OBS]`; saneamento é dever do **tribunal** `[NORMA]` | Normalização p/ texto puro `[OBS]`; de-para/agregação `[INF]` | Elastic mantém XML; sigilo replicado; auditoria de acesso `[OBS]` | Indexação por tribunal; resguardo de sigilosos/partes; rate limiting `[OBS]`/`[INF]` | Geração de datasets p/ IA `[OBS]`; fluxo de compartilhamento c/ Encarregado+DTIC `[NORMA]` |
| **Suporte / normativos** | Codex (Res. 446/22); MTD/MNI 2.2.2; Res. 331/20 `[OBS]` | Prêmio CNJ Qualidade; Res. 331/20; Res. 462/22 `[OBS]` | TPU (Res. 46/07); SCA Corporativo `[OBS]` | Elasticsearch; Datamart; auditoria Codex `[OBS]` | Elasticsearch API; Portaria 160/20; PDPJ-Br (Res. 335/20) `[OBS]` | **Res. 647/25** (controlador); Res. 332/20 (IA); LGPD; CF art. 5º LX `[OBS]`/`[NORMA]` |

> **Nota de ator primário (limitação estrutural assumida):** a raia "frontstage" continua servindo
> a quatro personas incompatíveis — tribunal-fornecedor, pesquisador/dev, gestor/magistrado e
> titular de dados. É por isso que metade das células fica vazia. Esta é uma **decisão consciente**:
> manter a matriz (Opção B) em vez de quebrar em blueprints por ator. A matriz funciona como
> *inventário diagnóstico*; não substitui o blueprint canônico por ator caso o destinatário exija o
> instrumento metodológico estrito. Ver seção 7.

---

## 3. Detalhamento por etapa

### Etapa 1 — Ingestão / Recepção

`[OBS]` Dois caminhos coexistem, em **transição já avançada** (`↘`): o envio clássico do DataJud —
o tribunal extrai e transmite **XML conforme o MTD** (Modelo de Transmissão de Dados, sobre o MNI
2.2.2, definido pelo DPJ via art. 4º da Res. 331/2020) por serviço REST — e o **Codex** (Res.
446/2022), que instala um microsserviço **Conversor** por tribunal, capaz de ler dados estruturados
**e** inteiro teor de documentos, com OCR (imagem→texto), normalizando para "texto puro" para IA.
`[NORMA]` Após qualificação/higidez via Codex, o tribunal é **desonerado** do MTD (art. 7º, Res.
446). `[OBS]` Vários tribunais já estão 100% integrados (TJRO foi o primeiro, abr/2024), o que torna
a coexistência um estado terminal de migração, não um traço permanente.

### Etapa 2 — Qualificação na Recepção (portão de conformidade)

`[OBS]` Há análise de higidez na recepção via Codex. `[NORMA]` O **saneamento** é responsabilidade
do **tribunal de origem** (Res. 446, art. 2º §2º: consonância com TPU, assuntos, movimentos e
órgãos) e a **validação/conferência da remessa** cabe ao GPJ do tribunal (Res. 462, art. 7º, VII).
Atenção ao selo: que a *norma* atribua isso ao tribunal é `[OBS]`; que os tribunais *de fato*
saneiem com qualidade uniforme é **não observado** — e o Prêmio CNJ de Qualidade existe justamente
porque não é uniforme.

### Etapa 3 — Processamento e Normalização (transformação para consumo)

`[OBS]` Normalização para texto puro (insumo de IA); OCR e extração de inteiro teor. `[INF]`
De-para de TPU/órgãos e agregações que alimentam Datamart e painéis — a modelagem do Datamart
("organizado por situações") tem fonte fraca (um resumo de webinar de 2023) e portanto é
rebaixada de `[OBS]` para `[INF]` em relação ao v1.

### Etapa 4 — Armazenamento em Camadas

`[OBS]` Três representações coexistem: **Elastic** (recebe e mantém o XML; um índice por tribunal),
**Datamart** (base intermediária) e a **Base do Painel de Estatísticas** (SIESPJ); em paralelo, o
**repositório Codex** (metadados + inteiro teor) como data lake para IA. O Codex **replica os níveis
de sigilo** e mantém **auditoria de acesso** (registro de quem acessou o quê). `[INF]` Infra de
nuvem e regras de retenção física não detalhadas em fonte pública.

### Etapa 5 — Disponibilização

`[OBS]` A **API Pública** é um endpoint **Elasticsearch por tribunal**
(`api-publica.datajud.cnj.jus.br/api_publica_{tribunal}/_search`): POST com Query DSL, auth por
APIKey (chave pública rotativa do DPJ), teto de 10.000 registros/consulta com paginação
`search_after`, expondo **metadados e movimentações, não o inteiro teor**, sob critérios da Portaria
160/2020 (resguardo de sigilosos e de dados de partes; CPF/CNPJ não indexável). `[OBS]` Em paralelo:
painéis públicos e fornecimento de **datasets para IA** (acesso local e por API) a tribunais e
universidades parceiras.

### Etapa 6 — Consumo, Pesquisa e Governança

**Consumidores terminais reais** `[OBS]` (a lacuna do v1): a **Plataforma Sinapses** recebe os
modelos de IA treinados sobre datasets do Codex; **universidades parceiras** (UnB, UFG, UFRN,
Unifor) treinam modelos com dados públicos do Codex; o **BNP — Banco Nacional de Precedentes** (Res.
444/2022) e painéis temáticos extraídos diretamente do Codex (ex.: Painel das Enchentes do RS, Mapa
Nacional do Tribunal do Júri) consomem a mesma base; pesquisadores/devs via API; gestores via
Justiça em Números. A RPJ/GPJ (Res. 462) usa o DataJud como fonte primária de pesquisa.

**Governança LGPD — agora resolvida em norma vigente** (corrige a lacuna 1.4 da auditoria):
`[OBS]` A **Res. 647/2025** (em vigor desde set/2025) define que **o CNJ atua como Controlador** dos
dados pessoais tratados no âmbito de suas atribuições, "sem prejuízo da atribuição dos tribunais e
conselhos em relação aos dados por eles custodiados" — ou seja, **co-controladoria** CNJ↔tribunais,
com o CNJ definindo finalidades e decisões essenciais. A regulamentação interna confirma o CNJ como
**controlador ou controlador conjunto** (e operador quando trata em nome de outro). O atendimento ao
titular passa por **Encarregado (DPO) + CGLGPD**, com prazo de 15 dias (prorrogável), e pedidos de
compartilhamento são instruídos com manifestação do Encarregado e do DTIC. A tensão
publicidade↔sigilo está ancorada nas **ADIs 4414 e 4638 do STF** (segredo de justiça abstrato e
generalizado é inconstitucional; transparência é a regra, restrição é exceção motivada).

> **Nota de escopo:** a Res. 647/2025 e a regulamentação de 2025 **pós-datam** a lista de normativos
> do meta-prompt original. Foram **incluídas de propósito**: são a norma operante da camada de
> governança em 2026, e omiti-las (como o v1 fez) seria reincidir no erro de descrever o projetado
> em vez do vigente. Confirmar na fonte se não houve alteração posterior.

---

## 4. Fail Points e Gargalos (com mecanismo, evidência, proveniência e trajetória)

| ID | Etapa | Fail point (mecanismo) | Proveniência | Trajetória |
|---|---|---|---|---|
| FP-1.1 | 1 | Heterogeneidade exige um Conversor por origem (~217 fontes); custo O(n) de integração | `[OBS]` | `↘` mitigando — consolidação de 36→14 sistemas processuais (PJe prioritário) |
| FP-1.2 | 1 | Dois pipelines (MTD-XML vs Codex) coexistindo; reconciliação transitória | `[OBS]` | `↘` mitigando — desoneração do MTD pós-higidez; tribunais chegando a 100% |
| FP-1.3 | 1 | Latência origem→repositório; **depende do caminho** (estatístico clássico ~30 dias vs Codex tempo real p/ tribunal integrado) | `[OBS]` | `↘` mitigando — Codex anuncia tempo real; era métrica do Prêmio |
| FP-2.1 | 2 | Saneamento descentralizado no tribunal → qualidade função da maturidade de 92 órgãos | `[NORMA]` (dever) + `[OBS]` (heterogeneidade real) | `→` estável |
| FP-2.2 | 2 | Conformidade TPU baixa o bastante p/ virar meta premiada (pisos de 95% classe/assunto, de-para órgãos) | `[OBS]` (existência da meta); **inferência** de que piso alto = dor real fica marcada `[INF]` | `↘` mitigando — pressão do Prêmio |
| FP-2.3 | 2 | Drift de versão de TPU entre tribunais | `[OBS]` (obrigação Res. 462 de usar versão recente) | `→` estável |
| FP-3.1 | 3 | Erro de OCR/extração propaga para modelos de IA a jusante | `[INF]` | `→` estável |
| FP-3.2 | 3 | Modelagem do Datamart é caixa-preta (linhagem não auditável externamente) | `[INF]` | `→` estável |
| FP-4.1 | 4 | Replicação de sigilo em múltiplas camadas (Elastic/Datamart/painel/API) — divergência = vazamento | `[OBS]` (replicação existe) / `[INF]` (risco de divergência) | `→` estável |
| FP-4.2 | 4 | Duplicação e linhagem entre Elastic, Datamart e Painel sem linhagem pública | `[INF]` | `→` estável |
| FP-5.1 | 5 | Teto de 10k e ausência de inteiro teor na API → extração em massa cara; NLP de peças exige outra via | `[OBS]` | `→` estável |
| FP-5.2 | 5 | Reidentificação por cruzamento (nome de parte + classe + órgão + data de ajuizamento) contra fontes externas, apesar de CPF não indexável | `[OBS]` (mecânica da API) / `[INF]` (viabilidade do ataque) | `→` estável |
| FP-5.3 | 5 | API em Beta; chave pública compartilhada e rotativa → risco de quota/rotação p/ consumidores | `[OBS]` (Beta em fonte de 2023 — **revalidar status 2026**) | `?` indeterminado |
| FP-6.1 | 6 | Qualidade na origem propaga direto para pesquisa (DataJud é fonte primária) | `[OBS]` | herda FP-2.x |
| FP-6.2 | 6 | Direito do titular (LGPD art. 18) sobre base massiva e majoritariamente pública por força constitucional; co-controladoria CNJ↔tribunal pode gerar atrito de competência | `[NORMA]` (fluxo prescrito na Res. 647/25); operação **não observada** | `↗` a observar — norma nova, implementação incipiente |
| FP-6.3 | 6 | Observabilidade: SLA, taxa de falha de job, MTTR e freshness por tribunal não consolidados publicamente — embora painéis de implantação existam | `[OBS]` (lacuna parcial; painéis cobrem *implantação*, não *operação do pipeline*) | `→` estável |

---

## 5. Normativos aplicáveis (podados — só os que tocam o fluxo de dados, com incidência)

| Norma | Incidência no blueprint | Proveniência |
|---|---|---|
| **Res. 331/2020** | Institui DataJud (fonte primária do SIESPJ); base do MTD (art. 4º) — Etapas 1, 2, 4 | `[OBS]` |
| **Res. 446/2022** | Codex como ferramenta oficial de extração; desoneração MTD (art. 7º); saneamento no tribunal (art. 2º §2º) — Etapas 1–4 | `[OBS]`/`[NORMA]` |
| **Res. 462/2022** | RPJ/GPJ; validação de remessa (art. 7º, VII); DataJud como fonte de pesquisa — Etapas 2, 6 | `[OBS]`/`[NORMA]` |
| **Res. 332/2020** | Governança/ética de IA — consumo Sinapses (Etapas 3, 6) | `[NORMA]` |
| **Res. 46/2007** | TPU (classes/assuntos/movimentos) — Etapas 2, 3 | `[OBS]` |
| **Res. 335/2020** | PDPJ-Br; PJe prioritário — Etapas 1, 5 | `[OBS]` |
| **Res. 444/2022** | BNP, consumidor terminal — Etapa 6 | `[OBS]` |
| **Res. 647/2025** | **Controladoria LGPD do CNJ**; fluxo de compartilhamento; direitos do titular — Etapa 6 | `[OBS]`/`[NORMA]` |
| **Portaria 160/2020** | Critérios da API Pública (resguardo de sigilosos/partes) — Etapa 5 | `[OBS]` |
| **LGPD (13.709/2018)** | Tratamento e direitos do titular — Etapas 1, 4, 5, 6 | `[NORMA]` |
| **CF/88, art. 5º, LX + ADIs 4414/4638** | Publicidade ressalvado sigilo; vedação a segredo abstrato — Etapas 5, 6 | `[OBS]` |

*Podados em relação ao v1:* Res. 334/2020 e Res. 363/2021 saíram do mapa principal — incidem na
governança LGPD dos **tribunais**, não no fluxo do data lake do CNJ; citá-las era padding. Mantidas
apenas como pano de fundo, não como suporte direto de etapa.

---

## 6. Atores por etapa

| Etapa | Atores | Papel | Proveniência |
|---|---|---|---|
| 1 | Tribunais (fonte); TI do tribunal; CNJ/Codex; GTs setoriais (ex.: GT-DataJudJT) | Extração e transmissão; operação do Conversor | `[OBS]` |
| 2 | GPJ do tribunal; DPJ/CNJ; unidade técnica de estatística/ciência de dados | Validar/conferir; sanear; diagnosticar qualidade | `[NORMA]`/`[OBS]` |
| 3 | Equipe técnica do CNJ; Codex (Conversor) | Normalização, texto puro, de-para, agregação | `[OBS]`/`[INF]` |
| 4 | Engenharia/DBA do CNJ | Operar Elastic/Datamart/Painel; replicar sigilo; auditar | `[INF]`/`[OBS]` |
| 5 | DPJ (chave pública); pesquisadores/devs; gestores | Liberar acesso; consumir API/painéis | `[OBS]` |
| 6 | **CNJ (Controlador)**; Encarregado/DPO; CGLGPD; Comitê Consultivo de Dados Abertos; DPJ/CPGEEO; RPJ/GPJ; Sinapses; universidades; ANPD (externo) | Governar LGPD/IA; atender titular; produzir pesquisa e modelos | `[OBS]`/`[NORMA]` |

---

## 7. Limitações assumidas e quando trocar de instrumento

1. **Ainda é matriz, não blueprint canônico — por decisão, não por desconhecimento.** Falta ator
   primário único, eixo temporal e as três linhas de serviço. Mantido assim porque o entregável
   esperado parece ser a matriz diagnóstica. **Gatilho para trocar:** se o destinatário exigir
   localizar handoffs e fronteiras de visibilidade por jornada, esta matriz não serve — aí quebra-se
   em 4 blueprints por ator (começar pelo pesquisador/dev, o mais auditável de ponta a ponta).
2. **Números são retrato datado, não estado vivo.** O valor corrente está no Painel de Monitoramento
   do Codex; conflito de contagem de documentos não reconciliado.
3. **`[INF]` remanescentes a fechar:** modelagem do Datamart, infra de armazenamento, rate limiting
   da API, status Beta da API em 2026, e operação real do fluxo de direito do titular sob a Res.
   647/2025 (norma nova).
4. **`[NORMA]` ≠ `[OBS]`:** tudo que está como `[NORMA]` é dever-ser prescrito; a verificação de que
   opera assim na prática é a próxima fronteira de pesquisa de campo (entrevistas/DPJ, painéis).

---

*Fontes primárias: atos.cnj.jus.br (Res. 331/20, 332/20, 446/22, 462/22, 647/25 e regulamentação CGLGPD 2025); datajud-wiki.cnj.jus.br (API Pública, MTD); portal CNJ/Justiça 4.0 (Codex, painéis, números de implantação); regulamentos do Prêmio CNJ de Qualidade; UNDP Brasil. Números de carga datados conforme notícias institucionais 2022–2024; estado corrente sujeito ao Painel de Monitoramento. Itens `[INF]` e `[NORMA]` pendentes de verificação operacional.*