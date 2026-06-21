# Transcrição do Grill-me — Service Blueprint AS-IS (Gestão de Dados do CNJ)

> Sessão de sabatina para destilar o AS-IS do Data Lake do CNJ (DataJud/Codex). As respostas
> refletem a arquitetura **verificada em fonte primária do CNJ** (Elasticsearch + Codex + Datamart),
> com marcação de proveniência: `[OBS]` observado, `[NORMA]` prescrito por norma, `[INF]` inferido.

## Instrução dada à IA
"Atue como um entrevistador especializado em service blueprints de serviço público. Me sabatine,
em no mínimo 6 rodadas, para mapear COMO o Data Lake do CNJ opera HOJE, cobrindo todas as camadas
do blueprint. Não aceite resposta vaga: peça evidência e separe o que é norma do que opera."

---

**Entrevistador:** Comece pela espinha. Quais são as etapas da jornada do dado, da origem ao consumo — e me dê o corte entre elas, não só os nomes.

**Entrevistado:** São seis etapas. (1) **Ingestão/Recepção** — o tribunal extrai e transmite. (2) **Qualificação na recepção** — portão de conformidade: "o dado pode entrar?". (3) **Processamento/Normalização** — "o dado vira o quê?". (4) **Armazenamento em camadas**. (5) **Disponibilização**. (6) **Consumo, pesquisa e governança**. O corte que importa é entre a 2 e a 3: a 2 valida conformidade na entrada (TPU, órgãos), a 3 transforma para consumo. `[OBS]`

---

**Entrevistador:** "O tribunal transmite" é vago. Por qual caminho, em qual formato, e isso é um caminho só?

**Entrevistado:** São dois caminhos coexistindo, em transição já avançada. O clássico é o **MTD** (Modelo de Transmissão de Dados), arquivos **XML** sobre o MNI 2.2.2, via serviço REST — definido pelo DPJ no art. 4º da Res. 331/2020. O novo é o **Codex** (Res. 446/2022): um microsserviço **Conversor** instalado por tribunal que "entende" o sistema processual de origem, extrai dados estruturados **e** inteiro teor, faz OCR e normaliza para "texto puro". Após análise de higidez via Codex, o tribunal é desonerado do MTD (art. 7º). `[OBS]` Vários tribunais já estão 100% no Codex — TJRO foi o primeiro, abr/2024. `[OBS]`

---

**Entrevistador:** Onde o dado fica armazenado? E cuidado: não me invente Kafka, Airflow ou ClickHouse se não houver evidência.

**Entrevistado:** Justo — e essa é a armadilha. A stack pública do DataJud **não** é ClickHouse/Kafka/Airflow; isso seria chute. O que há, confirmado, são três bases: **Elastic** (Elasticsearch — recebe o XML e mantém o formato, um índice por tribunal), **Datamart** (base intermediária "organizada por situações") e a **Base do Painel de Estatísticas** (SIESPJ). Em paralelo, o **repositório Codex** guarda metadados + inteiro teor como data lake para IA. `[OBS]` A modelagem interna do Datamart eu não tenho fonte forte — fica como `[INF]`.

---

**Entrevistador:** Disponibilização. Como o pesquisador efetivamente pega o dado, e quais os limites?

**Entrevistado:** A **API Pública** é literalmente um endpoint **Elasticsearch por tribunal**: `api-publica.datajud.cnj.jus.br/api_publica_{tribunal}/_search`, POST com Query DSL, auth por **APIKey** (chave pública rotativa do DPJ), teto de **10.000 registros por consulta** com paginação `search_after`. Expõe **metadados e movimentações, não o inteiro teor**. Sem SLA garantido, sem tempo real, sem webhooks — serve para histórico e jurimetria, não para prazo fatal (isso exige o DJe). `[OBS]` Em paralelo há painéis (Justiça em Números, temáticos) e datasets saneados para IA.

---

**Entrevistador:** Camada de bastidor. O que acontece que o cidadão nunca vê?

**Entrevistado:** O Conversor lendo e convertendo cada sistema de origem; OCR imagem→texto; normalização para texto puro; de-para de TPU e de órgãos contra o SCA Corporativo; indexação por tribunal no Elastic; **replicação dos níveis de sigilo** em todas as camadas; e **trilhas de auditoria de acesso** (quem acessou o quê) dentro do Codex. `[OBS]` A observabilidade pública cobre *implantação* (Painel de Implantação do Codex, Painel de Prontidão), não a *operação do pipeline* — SLA, falha de job e freshness por tribunal não são públicos. `[OBS]`

---

**Entrevistador:** Fail points. Me dê mecanismo e diga se está piorando ou melhorando, não só uma lista.

**Entrevistado:** (1) **Qualidade na origem** — saneamento é dever do tribunal (Res. 446, art. 2º §2º), descentralizado entre ~90 órgãos; mitigando sob pressão do Prêmio CNJ de Qualidade, que impõe pisos de 95% de classe/assunto válidos. (2) **Heterogeneidade** — um Conversor por *sistema processual* (~14–36 distintos, não por fonte); mitigando com a consolidação 36→14. (3) **Latência** — depende do caminho: ~30 dias no estatístico clássico vs tempo real no Codex integrado; mitigando. (4) **Teto de 10k e sem inteiro teor** na API — estável. (5) **Reidentificação** por cruzamento (nome de parte + classe + órgão + data) apesar de CPF não indexável — estável. (6) **Observabilidade do pipeline** — ponto cego permanente. `[OBS]`/`[NORMA]`

---

**Entrevistador:** Sigilo. Como a classificação afeta o fluxo, e qual é a base constitucional da tensão?

**Entrevistado:** A flag de sigilo viaja com o dado desde a origem; o Codex replica os níveis em cada camada; a API resguarda processos sigilosos e dados de partes (CPF/CNPJ não indexável, critérios da Portaria 160/2020). Não é "mascaramento" no sentido de DDM — é resguardo/não-indexação. A tensão publicidade↔sigilo ancora-se na **CF art. 5º, LX e LXXIX** e nas **ADIs 4414 e 4638 do STF**, que tornaram inconstitucional o segredo de justiça abstrato e firmaram a transparência como regra. `[OBS]`

---

**Entrevistador:** Governança e LGPD. Quem é o controlador? Não me responda "o DPO" genérico.

**Entrevistado:** Resolvido em norma recente: a **Res. 647/2025** e a **Portaria 369/2025** estabelecem o **CNJ como Controlador** dos dados tratados no âmbito de suas atribuições, "sem prejuízo da atribuição dos tribunais sobre os dados que custodiam" — uma **controladoria em camadas por domínio** (a Portaria admite controlador conjunto e operador). Atendimento ao titular via **Encarregado + CGLGPD**, prazo de 15 dias; compartilhamento instruído com manifestação do Encarregado e do DTIC; o **Comitê Consultivo de Dados Abertos** (Res. 334/2020) é ouvido em controvérsias. Ciclo de vida pela Portaria 369/2025, art. 6º: temporalidade, revisão bienal, eliminação. `[OBS]`/`[NORMA]` Segurança transversal pela **ENSEC-PJ (Res. 396/2021)**.

---

**Entrevistador:** Quem consome no fim da linha?

**Entrevistado:** **Sinapses** (modelos de IA treinados sobre datasets do Codex); **universidades** (UnB, UFG, UFRN, Unifor); **BNP** (Banco Nacional de Precedentes, Res. 444/2022); painéis temáticos extraídos direto do Codex (Enchentes do RS, Mapa do Tribunal do Júri); pesquisadores/devs via API; gestores via Justiça em Números; e a RPJ/GPJ (Res. 462), que usa o DataJud como fonte primária de pesquisa. `[OBS]`

---

**Entrevistador:** Última. O que você NÃO sabe, e o que é norma versus prática?

**Entrevistado:** Honestamente: a modelagem do Datamart, a infra física de retenção e o rate limiting da API são `[INF]`. E os deveres de **saneamento**, **validação de remessa** e o **fluxo de direito do titular** (Res. 647/2025, norma de set/2025) são `[NORMA]` — prescritos, mas eu não observei se ocorrem conforme na prática. Confirmar isso exige pesquisa de campo no DPJ, não busca documental.

**Entrevistador:** Bom. É isso que separa um AS-IS honesto de um inventário bonito. Encerrado.

---

*Transcrição consistente com `C_blueprint_asis.md` (v3). Todo o conteúdo descreve o **DataJud
público** como ele opera hoje, ancorado exclusivamente em documentação pública do CNJ
(atos.cnj.jus.br, datajud-wiki, portal Justiça 4.0). Não contém informação proprietária, de cliente
ou sob sigilo — por desenho, um AS-IS descreve o que existe publicamente, não arquiteturas internas
ou propostas de terceiros.*