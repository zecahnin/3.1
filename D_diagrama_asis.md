# Parte D — Diagrama da Jornada do Dado (CNJ Data Lake)
### Derivado do Service Blueprint AS-IS v3 · relações explícitas entre etapas e atores

Três representações complementares das mesmas relações: (1) fluxograma com setas rotuladas e loops
de feedback; (2) matriz RACI; (3) prosa estruturada de handoffs. Setas cheias = fluxo principal do
dado; setas pontilhadas = controle, feedback e governança transversal.

---

## 1. Fluxograma da jornada (Mermaid)

```mermaid
flowchart LR
  %% ===================== ZONAS / ATORES =====================
  subgraph T["Tribunal de origem"]
    T1["Sistema processual<br/>PJe, eproc, SAJ, PROJUDI"]
    GPJ["GPJ — valida e confere<br/>remessa (Res. 462)"]
  end

  subgraph CX["Extracao — Codex / MTD"]
    CONV["Conversor por tribunal<br/>estruturado + inteiro teor + OCR"]
    MTD["Envio XML-MTD<br/>servico REST (MNI 2.2.2)"]
  end

  subgraph REC["CNJ — Recepcao e Qualificacao"]
    HIG["Analise de higidez<br/>portao de conformidade"]
    DPJ["DPJ — diagnostico<br/>de qualidade"]
  end

  subgraph PROC["CNJ — Processamento e Armazenamento"]
    NORM["Normalizacao texto puro<br/>de-para TPU / orgaos"]
    ELASTIC["Elastic<br/>1 indice por tribunal"]
    DMART["Datamart"]
    PEST["Base Painel Estatistico<br/>SIESPJ"]
    CXREPO["Repositorio Codex<br/>data lake p/ IA"]
  end

  subgraph DISP["Disponibilizacao"]
    API["API Publica<br/>Elasticsearch /_search"]
    PAIN["Paineis<br/>Justica em Numeros / tematicos"]
    DSET["Datasets saneados p/ IA"]
  end

  subgraph CONS["Consumo"]
    DEV["Pesquisador / Dev<br/>via APIKey"]
    GEST["Gestor / Magistrado"]
    SIN["Sinapses — modelos IA"]
    BNP["BNP / Universidades"]
    TIT["Titular de dados"]
  end

  subgraph GOV["Governanca e Seguranca (transversal)"]
    ENC["Encarregado + CGLGPD<br/>Res. 647/25 + Port. 369/25"]
    CC["Comite Consultivo<br/>Res. 334/20"]
    SEG["ENSEC-PJ + sigilo<br/>+ retencao/temporalidade"]
  end

  %% ===================== FLUXO PRINCIPAL =====================
  T1 -->|"extracao"| CONV
  T1 -->|"XML-MTD"| MTD
  CONV -->|"dados normalizados"| HIG
  MTD -->|"metadados XML"| HIG
  HIG -->|"dado conforme"| NORM
  NORM --> ELASTIC
  NORM --> DMART
  NORM --> PEST
  NORM --> CXREPO
  ELASTIC -->|"indice consultavel"| API
  DMART --> PAIN
  PEST --> PAIN
  CXREPO -->|"dados saneados"| DSET
  API -->|"metadados sem inteiro teor"| DEV
  PAIN --> GEST
  DSET --> SIN
  DSET --> BNP

  %% ===================== LOOP DE QUALIDADE =====================
  HIG -.->|"nao-conformidade"| DPJ
  DPJ -.->|"feedback de qualidade"| GPJ
  GPJ -.->|"saneamento na origem"| T1

  %% ===================== DIREITO DO TITULAR =====================
  TIT -->|"requisicao LGPD"| ENC
  ENC -.->|"resposta em 15 dias"| TIT

  %% ===================== GOVERNANCA TRANSVERSAL =====================
  ENC -.->|"autoriza acesso/compartilhamento"| API
  ENC -.->|"manifestacao + DTIC"| DSET
  CC -.->|"consulta em controversias"| ENC
  SEG -.->|"sigilo + auditoria + retencao"| ELASTIC
  SEG -.->|"sigilo replicado"| CXREPO
  SEG -.->|"resguardo de partes"| API
```

> Leitura dos ciclos (o que torna isto uma jornada, não uma fila): o **loop de qualidade**
> (`HIG → DPJ → GPJ → T1 → reenvio`) é o que mantém o dado conforme; o **loop do titular**
> (`TIT → ENC → TIT`) materializa o direito LGPD; e a **governança transversal** (`ENC`, `CC`, `SEG`)
> não é etapa — é controle que incide sobre disponibilização, armazenamento e compartilhamento.

---

## 2. Matriz RACI (atividade × ator)

`R` Responsável (executa) · `A` Aprova/presta contas (uma por linha) · `C` Consultado · `I` Informado.

| Atividade / Handoff | Tribunal / TI | GPJ | DPJ / CNJ | Codex + Eng. CNJ | Encarregado / CGLGPD | Consumidores |
|---|:--:|:--:|:--:|:--:|:--:|:--:|
| Extração e transmissão na origem | **A·R** | C | I | R | — | — |
| Saneamento na origem | **A·R** | R | C | — | — | — |
| Validação/conferência da remessa | C | **A·R** | I | — | — | — |
| Higidez na recepção | I | I | **A** | R | — | — |
| Diagnóstico de qualidade (Prêmio) | I | C | **A·R** | C | — | — |
| Normalização e armazenamento | — | — | A | **R** | C | — |
| Replicação de sigilo / segurança | C | — | A | **R** | C | — |
| Disponibilização (API / painéis) | — | — | **A·R** | R | C | I |
| Compartilhamento de dados pessoais | C | — | A | C | **R** | I |
| Atendimento ao titular (LGPD, 15 dias) | C | — | A | I | **R** | — |
| Retenção / eliminação (ciclo de vida) | C | — | A | R | **A·R** | — |
| Produção de pesquisa / estatística | C | R | **A** | C | I | R |

> Pontos de tensão visíveis na RACI: o CNJ é `A` (controlador) em **compartilhamento** e
> **atendimento ao titular**, mas o tribunal é `A` na **origem** — é exatamente a fronteira da
> controladoria em camadas (FP-6.2), onde competências podem colidir.

---

## 3. Handoffs (relações explícitas, com gatilho e regra)

Cada handoff: **de → para · artefato · gatilho · regra/condição**.

- **H1 · Tribunal → Codex/MTD.** Artefato: dados estruturados + inteiro teor (Codex) ou XML-MTD.
  Gatilho: tramitação/baixa do processo (desde 1º/1/2020). Regra: MTD sobre MNI 2.2.2; Codex desonera
  o MTD após higidez (Res. 446, art. 7º).
- **H2 · Codex/MTD → Recepção (higidez).** Artefato: dados normalizados (texto puro) / metadados XML.
  Gatilho: chegada da remessa. Regra: portão de conformidade — só dado conforme segue.
- **H3 (loop) · Higidez → DPJ → GPJ → Tribunal.** Artefato: diagnóstico de não-conformidade →
  feedback de qualidade → saneamento na origem. Gatilho: falha de conformidade (classe/assunto/órgão
  inválido). Regra: saneamento é dever do tribunal (Res. 446, art. 2º §2º); GPJ valida (Res. 462,
  art. 7º VII); reenvio fecha o ciclo. Incentivo: Prêmio CNJ de Qualidade (pisos de 95%).
- **H4 · Recepção → Processamento.** Artefato: dado conforme. Gatilho: aprovação no portão. Regra:
  normalização para texto puro + de-para de TPU/órgãos (SCA Corporativo).
- **H5 · Processamento → Armazenamento.** Artefato: dado normalizado distribuído para Elastic
  (1 índice/tribunal), Datamart, Base Estatística (SIESPJ) e repositório Codex. Regra: sigilo
  replicado em todas as camadas; trilhas de auditoria (Port. 369/25, art. 6º).
- **H6 · Armazenamento → Disponibilização.** Artefato: índice consultável (API), agregações
  (painéis), datasets saneados (IA). Regra: API expõe metadados sem inteiro teor; CPF/CNPJ não
  indexável (Portaria 160/2020).
- **H7 · Disponibilização → Consumo.** Artefato: metadados (dev via APIKey), painéis (gestor),
  datasets (Sinapses/BNP/universidades). Regra: termo de uso; sem SLA/tempo real/webhooks.
- **H8 (loop) · Titular → Encarregado → Titular.** Artefato: requisição LGPD → resposta. Gatilho:
  exercício de direito (art. 18 LGPD). Regra: prazo de 15 dias prorrogável; instrução com Encarregado
  + DTIC (Res. 647/25; Port. 369/25).
- **H9 (transversal) · Encarregado/Comitê Consultivo → Disponibilização/Compartilhamento.** Artefato:
  autorização de acesso/compartilhamento. Gatilho: pedido de dados pessoais sob custódia. Regra:
  manifestação do Encarregado e do DTIC; Comitê Consultivo (Res. 334/20) ouvido em controvérsias.
- **H10 (transversal) · Segurança/Ciclo de vida → todas as camadas.** Artefato: regras de sigilo,
  auditoria, temporalidade e eliminação. Regra: ENSEC-PJ (Res. 396/21); revisão bienal e descarte
  por tabela de temporalidade (Port. 369/25, art. 6º).

---

*Derivado de `blueprint-asis-cnj-datalake-v3.md`. Proveniência e fontes constam do v3; os artefatos
e regras de cada handoff seguem os mesmos marcadores `[OBS]`/`[NORMA]`/`[INF]` daquela versão —
em especial, os deveres de saneamento, validação e atendimento ao titular são `[NORMA]` (prescritos,
não verificados em operação).*