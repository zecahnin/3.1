# Service Blueprint AS-IS — Gestão de Dados do CNJ (Data Lake / Pipeline de Dados)

> **Iteração 1.** Documento produzido a partir do meta-prompt, com a stack e os
> normativos **verificados em fonte primária** (atos.cnj.jus.br, datajud-wiki.cnj.jus.br,
> portal CNJ e regulamentos do Prêmio CNJ de Qualidade). Cada célula traz um marcador
> de proveniência para separar o que é **observado/documentado** do que é **inferido**:
>
> - `[OBS]` — confirmado em documentação pública do CNJ ou em normativo citado.
> - `[INF]` — inferência técnica plausível, **ainda não confirmada** em fonte. Tratar como hipótese.
>
> Esse marcador existe porque o maior risco de um AS-IS é descrever o sistema *projetado*
> como se fosse o *operante*, superestimando a maturidade. Onde está `[INF]`, é a fila de validação.

---

## 1. Contexto e correções de premissa em relação ao material original

Antes da tabela, três correções factuais que mudam a leitura do serviço:

1. **A stack de consulta é Elasticsearch, não Tableau/Spark genéricos.** `[OBS]` A API Pública
   do DataJud é literalmente um endpoint Elasticsearch por tribunal
   (`https://api-publica.datajud.cnj.jus.br/api_publica_{tribunal}/_search`), consultado via
   POST com Query DSL, autenticado por APIKey (chave pública rotativa do DPJ/CNJ), com teto de
   10.000 registros por consulta e paginação por `search_after`. Qualquer blueprint que não
   nomeie o Elasticsearch está descrevendo outro sistema.

2. **Existem DOIS caminhos de ingestão coexistindo, não um.** `[OBS]`
   (a) o envio "clássico" do DataJud — o tribunal extrai e transmite arquivos **XML conforme o
   MTD** (Modelo de Transmissão de Dados, baseado no MNI 2.2.2, definido pelo DPJ via art. 4º da
   Res. 331/2020) por serviço REST; e (b) o **Codex** (Res. 446/2022), ferramenta oficial de
   extração que instala um microsserviço *Conversor* por tribunal, capaz de ler dados
   estruturados **e** inteiro teor de documentos (com OCR), normalizando para "texto puro" para IA.
   Após qualificação/higidez via Codex, o tribunal é **desonerado** do envio MTD (art. 7º da
   Res. 446/2022). Ou seja: o AS-IS é um período de **convivência de dois pipelines**.

3. **A camada de armazenamento tem nome e forma.** `[OBS]` O CNJ expõe três bases distintas:
   **Elastic** (recebe os XML e mantém o formato), **Datamart** (base intermediária "organizada
   por situações") e a **Base do Painel de Estatísticas** (SIESPJ). O Codex é um repositório
   central paralelo de metadados + inteiro teor, voltado a IA.

**Âncoras quantitativas** `[OBS]` (jun/2023, números públicos do CNJ): ~92 tribunais e conselhos,
~158 fontes de dados conectadas ao Codex, ~144 milhões de processos e ~3,6 bilhões de documentos
armazenados. A API cobre 91 tribunais com índice próprio por tribunal. Atualização **não é tempo
real** — defasagem de horas a dias, variável por tribunal.

---

## 2. Tabela Blueprint AS-IS

Linhas = camadas do blueprint. Colunas = 6 etapas da jornada do dado (da origem ao consumo).

| Camada \\ Etapa | **1. Ingestão / Recepção** | **2. Qualificação e Saneamento** | **3. Processamento e Padronização** | **4. Armazenamento em Camadas** | **5. Disponibilização** | **6. Consumo, Pesquisa e Governança** |
|---|---|---|---|---|---|---|
| **Evidências físicas/digitais** | `[OBS]` Sistemas processuais de origem (PJe, eproc, PROJUDI, SAJ etc.); arquivos XML-MTD; agente/Conversor Codex instalado no tribunal | `[OBS]` Painel de Qualidade de Dados; Painel de Saneamento; regras de pontuação do Prêmio CNJ de Qualidade; relatórios de higidez | `[INF]` Logs de carga/conversão Codex; `[OBS]` Tabelas Processuais Unificadas (TPU) e tabela de-para de órgãos (SCA Corporativo) | `[OBS]` Bases Elastic, Datamart e Painel de Estatísticas; `[OBS]` repositório Codex (metadados + inteiro teor) | `[OBS]` API Pública DataJud (`/_search`); Painéis públicos (Justiça em Números, Estatística, Produtividade); chave pública na Wiki | `[OBS]` Portais de pesquisa; relatórios Justiça em Números; `[INF]` ambientes analíticos internos via solicitação por e-mail |
| **Jornada do "cidadão" (frontstage)** — *ver nota de atores abaixo* | `[OBS]` Tribunal (fornecedor) configura extração/envio e concede recepção | *(não visível ao consumidor final)* | *(não visível)* | *(não visível)* | `[OBS]` Pesquisador/dev obtém APIKey e consulta a API; `[OBS]` gestor acessa painéis | `[OBS]` Pesquisador roda diagnóstico; `[OBS]` GPJ produz estatística; `[INF]` titular exerce direito LGPD (ver fail point 6.2) |
| **Linha de frente (onstage)** | `[OBS]` Equipe de TI do tribunal opera o envio; `[OBS]` suporte CNJ via sistema de demandas (ex.: GT-DataJudJT) | `[OBS]` GPJ do tribunal valida e confere remessas (Res. 462, art. 7º, VII); DPJ/CNJ devolve diagnóstico de qualidade | `[INF]` Equipe técnica do CNJ acompanha jobs de conversão/normalização | `[INF]` DBAs/engenharia do CNJ operam as bases | `[OBS]` Liberação de acesso a bases internas mediante solicitação; `[OBS]` documentação na Wiki | `[OBS]` DPJ coordena a RPJ; capacitação dos GPJs |
| **Bastidor (backstage)** | `[OBS]` Tribunal extrai dados/inteiro teor; Conversor Codex "entende" o sistema de origem; OCR imagem→texto; transmissão XML-MTD ou Codex | `[OBS]` Análise de higidez na recepção via Codex; `[OBS]` saneamento é responsabilidade do **tribunal** (Res. 446, art. 2º §2º) — consonância com TPU e órgãos | `[OBS]` Normalização para texto puro (IA); `[INF]` enriquecimento/de-para; `[INF]` agregações para datamart e painéis | `[OBS]` Elastic mantém o XML; Datamart organiza por situação; `[OBS]` Codex replica níveis de sigilo; `[OBS]` auditoria de acesso (quem acessou o quê) | `[OBS]` Indexação por tribunal no Elastic; `[OBS]` resguardo de sigilosos e dados de partes (CPF/CNPJ não indexável na API); `[INF]` rate limiting | `[OBS]` Execução de pesquisas sobre DataJud como fonte primária do SIESPJ; `[OBS]` alimentação de soluções de IA (gov. Res. 332) |
| **Sistemas de suporte / normativos** | `[OBS]` Codex (Res. 446/2022); MTD/MNI 2.2.2; serviço REST; Res. 331/2020 | `[OBS]` Prêmio CNJ de Qualidade; Painéis de Qualidade/Saneamento; Res. 331/2020; Res. 462/2022 | `[OBS]` TPU (Res. 46/2007); SCA Corporativo; Codex | `[OBS]` Elasticsearch; Datamart; `[INF]` infra de nuvem/on-prem; auditoria Codex | `[OBS]` Elasticsearch API; Portaria 160/2020 (critérios da API); PDPJ-Br/PSPJ (Res. 335/2020, 455/2022) | `[OBS]` DPJ; CPGEEO; RPJ/GPJ (Res. 462); Res. 332/2020 (IA); Res. 334/2020; LGPD (Lei 13.709/2018) |

> **Nota crítica sobre a raia "cidadão":** o serviço **não tem um ator primário único**. A coluna
> mistura quatro personas com objetivos incompatíveis — tribunal-fornecedor (push de dados),
> pesquisador/dev (consulta), gestor/magistrado (painéis) e titular de dados (direito LGPD). É por
> isso que metade das células do frontstage fica vazia. Isso é uma limitação estrutural do formato
> de matriz herdado e está endereçada na seção 6 (agenda da iteração 2).

---

## 3. Fail Points e Gargalos (ancorados em mecanismo e evidência)

Cada fail point indica **etapa**, **mecanismo concreto**, **evidência** e **proveniência**.
Onde a frequência/severidade não é pública, isso vira um **achado** (lacuna de observabilidade),
não um hedge.

### Etapa 1 — Ingestão / Recepção

- **FP-1.1 Heterogeneidade exige um Conversor por origem.** `[OBS]` ~158 fontes / múltiplos
  sistemas processuais; o Codex depende de um microsserviço Conversor customizado por tribunal.
  Cada nova origem é custo de integração e ponto de divergência. *Impacto:* manutenção O(n) em
  fontes; atrasos de onboarding.
- **FP-1.2 Dois pipelines coexistindo (MTD-XML vs Codex).** `[OBS]` Durante a migração, parte dos
  tribunais ainda envia por MTD e parte já está em Codex (desoneração só ocorre após higidez,
  art. 7º Res. 446). *Impacto:* dupla fonte de verdade transitória; regras de reconciliação.
- **FP-1.3 Latência de transmissão é problema reconhecido — e medido.** `[OBS]` A latência entre a
  persistência no sistema de origem e a chegada ao Codex/DataJud é **item de pontuação do Prêmio
  CNJ de Qualidade**. O CNJ só transforma algo em métrica premiada quando é dor real. *Impacto:*
  defasagem horas–dias; a API **não serve para prazo fatal** (precisa do DJe). `[OBS]`

### Etapa 2 — Qualificação e Saneamento

- **FP-2.1 Saneamento é descentralizado e fica no tribunal.** `[OBS]` Res. 446, art. 2º §2º:
  cabe ao **tribunal** transformar/sanear para consonância com TPU, assuntos, movimentos e órgãos.
  Qualidade vira função da maturidade de 92 órgãos distintos. *Impacto:* inconsistência
  estrutural na base nacional; "lixo na origem".
- **FP-2.2 Conformidade de TPU é baixa o bastante para virar meta premiada.** `[OBS]` O Prêmio
  exige pisos como **95% de classe válida** e **95% de assunto válido** nas TPUs, e **de-para de
  órgãos ≥95%**. Pisos altos sinalizam que o estado atual fica abaixo deles em vários tribunais.
  *Impacto:* registros com classe/assunto/órgão inválidos contaminam estatística e pesquisa.
- **FP-2.3 Drift de versão de TPU.** `[OBS]` A Res. 462 obriga GPJs a "atuar para que as TPUs
  sejam usadas na versão mais recente" — obrigação só existe porque há defasagem real entre
  tribunais. *Impacto:* mesma classe/assunto codificada de forma distinta entre origens.

### Etapa 3 — Processamento e Padronização

- **FP-3.1 Normalização para "texto puro" depende de OCR/extração.** `[OBS]` O Codex faz
  imagem→texto e extração de inteiro teor. *Impacto `[INF]`:* erro de OCR e extração propaga para
  os modelos de IA alimentados a jusante.
- **FP-3.2 Modelagem do Datamart "por situação" é caixa-preta pública.** `[INF]` Não há
  documentação pública das regras de derivação do Datamart. *Achado:* linhagem da camada
  intermediária não é auditável externamente.

### Etapa 4 — Armazenamento em Camadas

- **FP-4.1 Replicação de sigilo em múltiplas camadas.** `[OBS]` O Codex precisa replicar níveis de
  sigilo/segredo de justiça em todas as cópias (Elastic, Datamart, painéis, API). *Impacto:*
  qualquer divergência de regra entre camadas é vazamento potencial de processo sigiloso ou de
  dado de parte.
- **FP-4.2 Duplicação e linhagem entre Elastic, Datamart e Painel.** `[INF]` Três representações
  do mesmo dado sem linhagem pública. *Impacto:* divergência silenciosa entre o que a API retorna
  e o que o painel mostra.

### Etapa 5 — Disponibilização

- **FP-5.1 Teto de 10k e ausência de inteiro teor na API.** `[OBS]` Elasticsearch limita 10.000
  registros/consulta (mitigado por `search_after`); a API expõe **metadados e movimentações, não
  o texto integral**. *Impacto:* extração em massa é cara; casos de uso de NLP em peças exigem
  outra via (Codex/solicitação).
- **FP-5.2 Granularidade do controle de acesso na fronteira público/sigiloso.** `[OBS]` Conciliar
  publicidade (CF art. 5º, LX) com sigilo e proteção de partes no nível da consulta. CPF/CNPJ não
  é indexável na API por LGPD, mas nome de parte é pesquisável. *Impacto:* superfície de
  reidentificação por cruzamento.
- **FP-5.3 API pública como ponto único e ainda em Beta.** `[OBS]` A documentação descreve a API
  como Beta; chave pública compartilhada e rotativa. *Impacto `[INF]`:* disponibilidade/quota e
  rotação de chave como risco operacional para consumidores.

### Etapa 6 — Consumo, Pesquisa e Governança

- **FP-6.1 Dependência da qualidade na origem para pesquisa.** `[OBS]` A Res. 462 fixa DataJud
  como fonte primária da pesquisa judiciária; FP-2.x propaga direto para os diagnósticos.
- **FP-6.2 Direitos do titular em base de 144M processos.** `[OBS]` Operacionalizar acesso,
  correção e eliminação (LGPD art. 18) sobre base massiva e majoritariamente pública por força
  constitucional. *Achado:* não há evidência pública de fluxo self-service de direito do titular
  específico para o DataJud — marcar como **`[INF]` lacuna a validar**, não como capacidade
  existente.
- **FP-6.3 Observabilidade do pipeline não é pública.** `[INF]` Não há SLA, taxa de falha de job,
  MTTR ou freshness por tribunal publicados de forma consolidada. *Achado:* sem isso, fail points
  acima não têm frequência×severidade — é a principal lacuna de auditabilidade do AS-IS.

---

## 4. Normativos aplicáveis (mapeados por função)

| Norma | O que institui / regula | Onde incide no blueprint |
|---|---|---|
| **Res. 331/2020** `[OBS]` | DataJud como fonte primária do SIESPJ; base do MTD (art. 4º) | Etapas 1, 2, 4 |
| **Res. 446/2022** `[OBS]` | Plataforma Codex como ferramenta oficial de extração; desoneração do MTD pós-higidez (art. 7º); saneamento no tribunal (art. 2º §2º); LGPD (art. 9º) | Etapas 1, 2, 3, 4 |
| **Res. 332/2020** `[OBS]` | Ética, transparência e governança de IA no Judiciário | Etapas 3, 6 |
| **Res. 462/2022** `[OBS]` | Gestão de dados/estatística; cria RPJ e GPJ; validação de remessas (art. 7º, VII); DataJud como fonte primária de pesquisa | Etapas 2, 6 |
| **Res. 46/2007** `[OBS]` | Tabelas Processuais Unificadas (classes, assuntos, movimentos) | Etapas 2, 3 |
| **Res. 335/2020** `[OBS]` | PDPJ-Br; mantém PJe como sistema prioritário | Etapas 1, 5 |
| **Res. 455/2022** `[OBS]` | Portal de Serviços do Poder Judiciário (PSPJ) na PDPJ-Br | Etapa 5 |
| **Res. 334/2020** `[OBS]` | Comitê Consultivo de Dados Abertos e Proteção de Dados | Etapa 6 |
| **Res. 363/2021** `[OBS]` | Medidas de adequação dos tribunais à LGPD | Etapas 4, 6 |
| **Portaria 160/2020** `[OBS]` | Critérios da API Pública (resguardo de sigilosos e dados de partes) | Etapa 5 |
| **Lei 13.709/2018 (LGPD)** `[OBS]` | Tratamento de dados pessoais; direitos do titular (art. 18) | Etapas 1, 4, 5, 6 |
| **CF/88, art. 5º, LX** `[OBS]` | Publicidade dos atos processuais, ressalvado o sigilo | Etapas 5, 6 |

> **Nota:** o material original citava Res. 647/2025 e Portaria 369/2025. Elas **não estão no
> escopo deste meta-prompt** e não foram verificadas nesta iteração — deixadas fora de propósito
> para não misturar dado confirmado com não confirmado. Validar na iteração 2 se forem mantê-las.

---

## 5. Atores envolvidos por etapa

| Etapa | Atores | Papel | Proveniência |
|---|---|---|---|
| 1. Ingestão | Tribunais (fonte); TI do tribunal; CNJ/Codex; GT setoriais (ex.: GT-DataJudJT) | Extração e transmissão (MTD/Codex); operação do Conversor | `[OBS]` |
| 2. Qualificação | **GPJ** do tribunal; **DPJ/CNJ**; unidade técnica de estatística e ciência de dados | Validar/conferir remessa; sanear; diagnosticar qualidade | `[OBS]` |
| 3. Processamento | Equipe técnica do CNJ; Codex (Conversor) | Normalização, texto puro, de-para, agregação | `[OBS]`/`[INF]` |
| 4. Armazenamento | Engenharia/DBA do CNJ | Operar Elastic/Datamart/Painel; replicar sigilo; auditar acesso | `[INF]`/`[OBS]` |
| 5. Disponibilização | DPJ (chave pública); pesquisadores/devs; gestores | Liberar acesso; consumir API/painéis | `[OBS]` |
| 6. Consumo/Governança | **DPJ**, **CPGEEO**, **RPJ/GPJ**; pesquisadores; soluções de IA; titulares de dados | Coordenar pesquisa/estatística; governar IA e LGPD; exercer direitos | `[OBS]` |

**Governança nominal (corrige o "DPO/Comitê genérico" do original):** o dono operacional da
estatística e da pesquisa é o **DPJ — Departamento de Pesquisas Judiciárias**; a supervisão é da
**CPGEEO — Comissão Permanente de Gestão Estratégica, Estatística e Orçamento** (art. 11, Res. 462).
A rede executora é **RPJ + GPJs** por tribunal. `[OBS]`

---

## 6. Limitações desta iteração e agenda da iteração 2

Honestidade de escopo: esta iteração **executou o formato do meta-prompt** (matriz camadas ×
etapas) e o melhorou em duas frentes que **não** exigem mudar a estrutura — (a) ancoragem em stack
e normativos reais, (b) marcação `[OBS]`/`[INF]`. O que ela **ainda não é** — e o que a iteração 2
deveria corrigir:

1. **Não é um blueprint canônico.** Falta o essencial: um **ator primário único** por blueprint, o
   **eixo temporal** (latência por etapa) e as **três linhas** (interação, visibilidade, interação
   interna). A matriz atual é, na prática, um excelente *inventário de arquitetura* — mas inventário
   não localiza handoff nem ponto de falha de serviço. Proposta: **quebrar em 4 blueprints por
   ator** — (i) tribunal-fornecedor, (ii) pesquisador/dev, (iii) gestor/magistrado, (iv) titular
   LGPD — cada um com sua jornada no tempo.
2. **Faltam métricas por etapa.** Volume, *freshness*/defasagem, latência de consulta, taxa de
   erro de carga, custo. Onde o número não é público, fica registrado como achado de
   observabilidade (FP-6.3).
3. **Os `[INF]` precisam virar `[OBS]` ou cair.** Em especial: modelagem do Datamart, infra de
   armazenamento, rate limiting da API, e existência (ou não) de fluxo de direito do titular.
4. **Reescrever fail points em FMEA** (frequência × severidade × detecção) assim que houver dado
   de observabilidade.

**Sugestão de próximo passo:** começar a iteração 2 pelo blueprint do **pesquisador/dev**, que é o
de maior valor analítico e o mais auditável (a jornada inteira passa pela API pública, que é
observável de fora).

---

*Fontes primárias consultadas: atos.cnj.jus.br (Res. 331/2020, 446/2022, 462/2022), datajud-wiki.cnj.jus.br (API Pública, MTD, Acesso), portal CNJ (Codex, legislação Justiça 4.0), regulamentos do Prêmio CNJ de Qualidade. Documento sujeito a revisão conforme validação dos itens `[INF]`.*