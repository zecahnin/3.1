# Auditoria do Service Blueprint AS-IS v1 (CNJ Data Lake)

> Auditoria adversarial da saída `blueprint-asis-cnj-datalake-v1.md`, no mesmo formato
> de crítica usado contra o documento original. Sem complacência: o objetivo é achar o que
> está errado, não defender o autor. Vários achados abaixo foram **verificados em fonte**
> antes de virarem acusação.

---

## Veredito em uma linha

O v1 corrigiu a stack (Elasticsearch, Codex, MTD) e introduziu marcação de proveniência —
ganhos reais — mas **reincidiu no pecado cardinal que ele mesmo acusou no original**: apresentar
um estado não-atual como atual. As âncoras numéricas estão erradas por ordem de grandeza, e o
marcador `[OBS]` é frouxo o bastante para rotular *prescrição normativa* como *observação
operacional*. Continua sendo um bom inventário de arquitetura; ainda não é um blueprint, e agora
também não é um AS-IS confiável em números.

---

## 1. O que está faltando (lacunas)

**1.1 Os números estão errados, não só velhos — e isso é o achado central.**
O v1 usou "144M processos / 3,6 bi documentos / 158 fontes / 92 tribunais (jun/2023)" como
*âncoras quantitativas* de um AS-IS. Verificação:

| Data | Processos | Documentos | Fontes | Tribunais |
|---|---|---|---|---|
| nov/2022 | ~109 M | — | 146 | 87 |
| jun/2023 (usado no v1) | 144 M | 3,6 bi | 158 | 92 |
| abr/2024 | 266,3 M | 7,3 bi | — | — |
| ago/2024 | 285 M | **12 tri (?)** | 217 | 93 |

Dois problemas: (a) o v1 fixou o retrato de jun/2023 num documento de estado atual, subestimando
processos em ~2× e documentos em ordens de grandeza; (b) as **próprias fontes do CNJ conflitam**
(7,3 bi em abr/2024 vs "12 trilhões" em ago/2024 — este último quase certamente erro de fonte ou
contagem diferente). O correto seria nunca ter cravado um número único com `[OBS]`, e sim datar e
sinalizar o conflito. Ambos os retratos (abr e ago/2024) **antecedem meu cutoff** — não havia
desculpa de recência.

**1.2 Sinapses ausente.** A plataforma de IA que de fato consome os datasets do Codex
("dados saneados disponibilizados aos tribunais para modelos de IA, compartilhados na Plataforma
Sinapses") não aparece no mapa. É o consumidor terminal da Etapa 6 e ficou de fora.

**1.3 Outros consumidores terminais omitidos.** BNP (Banco Nacional de Precedentes, Res. 444/2022),
DJEN/Domicílio Judicial Eletrônico (relevante ao próprio fail point "API não serve para prazo
fatal"), e o ecossistema PDPJ-Br real (marketplace, login único, consolidação de 36→14 sistemas
processuais). Tratei a PDPJ como nota de rodapé; ela é estrutura.

**1.4 Controladoria LGPD não estabelecida.** Troquei o "DPO genérico" do original por "DPJ/CPGEEO"
— mas esses são órgãos de governança de **estatística e pesquisa**, não necessariamente o
**controlador** do dado pessoal no DataJud. A pergunta central da Etapa 6 (quem é controlador:
CNJ? tribunal de origem? co-controladoria?) ficou sem resposta, e a ANPD não aparece como ator
externo. Substituí uma imprecisão por outra e chamei de correção.

**1.5 Falta o vetor de evolução.** O sistema muda rápido: heterogeneidade caindo (36→14 sistemas),
tribunais chegando a 100% de carga, Codex migrando para tempo real. Um AS-IS estático trata como
permanentes vários fail points que estão **mitigando**. Sem trajetória, o diagnóstico envelhece
no dia seguinte.

**1.6 Métricas reais existiam e não foram puxadas.** O CNJ publica Painel de Monitoramento da
Implantação do Codex, Painel de Prontidão e o Justiça em Números 2025. Eu admiti a lacuna de
observabilidade (FP-6.3) como se o dado não existisse — mas parte dele é público. Admitir a lacuna
não a fecha quando a fonte está a uma busca de distância.

---

## 2. O que está vago/impreciso

**2.1 "Não é tempo real, defasagem horas a dias" `[OBS]` — generalização falsa.** O Codex
agora entrega/anuncia **tempo real** para tribunais 100% integrados; a defasagem de ~30 dias era do
caminho estatístico clássico. A latência depende do *caminho* (API/painel estatístico vs Codex) e
do *grau de integração do tribunal*. Apresentei um caso particular como verdade geral, com selo de
observado.

**2.2 "Dois pipelines coexistindo" como característica estrutural — é transição.** A coexistência
MTD↔Codex é um estado **transitório e já avançado** (vários tribunais 100% Codex, desoneração do
MTD após higidez). Descrevi condição de migração como traço permanente do AS-IS.

**2.3 O marcador `[OBS]` é grosseiro e auto-indulgente.** Ele funde duas coisas distintas:
"documentado que a *regra* existe" (normativo) e "observado que a *prática* ocorre". Exemplo:
"saneamento é responsabilidade do tribunal (Res. 446, art. 2º §2º)" recebeu `[OBS]` — mas isso é a
**norma**; se os tribunais de fato saneiam é *não observado*. Marquei prescrição como observação —
literalmente a confusão AS-IS/projetado que afirmei ter resolvido. Falta um terceiro nível:
`[NORMA]` (prescrito) ≠ `[OBS]` (operante).

**2.4 "Piso premiado = dor real abaixo dele" — inferência vestida de fato.** No corpo dos fail
points apresentei isso sem marcar como inferência. É plausível, mas é salto lógico: um piso de 95%
também pode ser fácil para a maioria. Confiança mal calibrada num ponto que sustenta dois fail
points (FP-2.2, FP-2.3).

**2.5 "Datamart organizado por situações" `[OBS]` — fonte fraca.** A base é uma única página
secundária (TST) resumindo um webinar de 2023. Isso não sustenta um `[OBS]`; deveria ser `[INF]`
ou `[OBS-fraco]`. Apliquei o selo forte a uma evidência fraca.

---

## 3. O que precisa ser mais específico

**3.1 Números:** trocar 144M/3,6bi por faixa datada (abr–ago/2024) **com o conflito de fontes
explícito**, e idealmente puxar o número corrente do Painel de Monitoramento. Latência vira
**campo datado por caminho** (API estatística vs Codex vs grau de integração), não adjetivo.

**3.2 Fronteira difusa entre Etapa 2 e Etapa 3.** "Qualificação/Saneamento" e
"Processamento/Padronização" se sobrepõem — saneamento *é* processamento, e de-para/TPU aparece
nas duas. Definir o corte (ex.: Etapa 2 = validação de conformidade na recepção; Etapa 3 =
transformação para consumo) ou fundir.

**3.3 Controladoria LGPD:** nomear controlador e operador do dado pessoal antes de discutir
direitos do titular. Sem isso, FP-6.2 é abstrato.

**3.4 Superfície de reidentificação:** "CPF não indexável, nome pesquisável" precisa do mecanismo
concreto — reidentificação por cruzamento (nome + classe + órgão + data de ajuizamento) contra
fontes externas. Hoje é afirmação, não análise.

**3.5 Normativos com padding.** Res. 334/2020, Res. 363/2021 e o PSPJ entraram de índice de
legislação, não de papel operacional **verificado neste pipeline**. Listar norma porque existe ≠
demonstrar onde ela incide. Podar os que não tocam o fluxo de dados ou justificar a incidência.

---

## 4. Sugestões de melhoria

1. **Três níveis de proveniência**, reclassificando toda célula: `[OBS]` (observado em operação,
   painel ou dado público), `[NORMA]` (prescrito por normativo, não verificado em operação),
   `[INF]` (inferência técnica). Isso conserta o problema que o marcador atual finge resolver.

2. **Puxar números reais e datados** dos painéis públicos (Implantação do Codex, Prontidão,
   Justiça em Números 2025), com data ao lado de cada figura e o conflito de fontes sinalizado.

3. **Adicionar vetor de trajetória** por fail point: está *mitigando*, *estável* ou *agravando*?
   (Ex.: heterogeneidade → mitigando, 36→14 sistemas. Latência → mitigando, Codex tempo real.)
   Um AS-IS de sistema vivo precisa de derivada, não só de posição.

4. **Mapear o consumo terminal de verdade:** Sinapses, BNP, painéis estatísticos, pesquisa
   acadêmica via API, IA dos tribunais (ex.: Alei/TRF1). A Etapa 6 precisa nomear consumidores.

5. **Resolver a controladoria LGPD** (controlador/operador/ANPD) antes de qualquer afirmação sobre
   direito do titular.

6. **A questão estrutural, agora sem rodeio:** continua sendo matriz de arquitetura, não blueprint
   (sem ator primário único, sem eixo temporal, sem as três linhas). Eu apontei isso no v1 e
   **não corrigi** — adiei para "iteração 2". O ponto não é mais de conhecimento, é de decisão.
   Se a próxima iteração também adiar, o documento nunca vira blueprint. Recomendação: parar de
   produzir matriz e quebrar em blueprints por ator (começar pelo pesquisador/dev), aceitando que
   isso descarta o formato herdado do meta-prompt.

---

## Meta-observação (a mais importante)

O padrão de falha que se repete entre o original e o meu v1 é o mesmo: **transmitir mais maturidade
e mais certeza do que os dados sustentam.** No original era stack chutada e fail points no
condicional; no meu v1 é número errado com selo de `[OBS]` e norma apresentada como prática. A
correção da iteração 2 não é cosmética (mais células, mais normativos) — é epistêmica: separar
rigorosamente *o que sei que opera* de *o que a norma manda operar* de *o que eu suponho*, e datar
tudo. Sem isso, cada iteração fica mais bem-vestida e igualmente não-confiável.