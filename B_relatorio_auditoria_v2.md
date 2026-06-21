# Auditoria do Service Blueprint AS-IS v2 (CNJ Data Lake)

> Quarta rodada. Responde às quatro perguntas colocadas: (1) o que ainda melhora;
> (2) normativos corretamente vinculados; (3) camadas completas; (4) consistência interna.
> Sem complacência — a versão que "parece pronta" é a que passa com defeito.

---

## Veredito

O v2 fez o que prometeu na dimensão epistêmica (proveniência em três níveis, números datados,
trajetória, controladoria LGPD). Mas tem **um auto-tiro de consistência** (podei um normativo e
depois usei o órgão que ele cria como ator), **dois marcadores fora da própria legenda**, e uma
**lacuna de completude relevante para um sistema que lida com sigilo**: não há camada de segurança
da informação. Além disso, a moldura "upgrade não-volumétrico" se desmente: o v2 cresceu.

---

## 4. Consistência interna (respondo esta primeiro — é onde estão os erros mais duros)

**4.1 Auto-tiro: podei a Res. 334/2020 mas uso o comitê que ela cria como ator.**
Na seção 5 declarei a Res. 334/2020 "padding" e a removi do mapa principal. Mas na seção 6 (Atores,
Etapa 6) listo o **"Comitê Consultivo de Dados Abertos e Proteção de Dados"** como ator de
governança — e esse comitê é **instituído justamente pela Res. 334/2020**. Pior: a Res. 647/2025
(que mantive) manda ouvir esse comitê na resolução de controvérsias. Ou seja, removi a norma que
cria um ator do qual dependo em dois lugares. Isso é exatamente o tipo de inconsistência que a
auditoria deve pegar: **a Res. 334 não é padding — é load-bearing para a Etapa 6.** Reinserir.

**4.2 Dois marcadores fora da legenda.** A legenda de trajetória define só três símbolos:
`↘` mitigando, `→` estável, `↗` agravando. Mas no corpo eu uso:
- **FP-6.2** marcado `↗` com a glosa "a observar — norma nova". `↗` significa *agravando* pela
  minha própria legenda — e a situação de direito do titular sob a Res. 647/2025 não está
  *agravando*; está *indeterminada/nova*. Conflei "novo/incerto" com "piorando".
- **FP-5.3** marcado `?`, que **não existe na legenda**.

Conserto: criar um quarto estado explícito (`◇` novo/indeterminado) e reclassificar FP-6.2 e FP-5.3
para ele. Símbolo tem que bater com legenda — senão a marcação de trajetória, que é a inovação do
v2, perde credibilidade.

**4.3 "217 fontes" usado como prova de "um Conversor por origem" — conceito trocado.** Em FP-1.1
uso ~217 *fontes de dados* como evidência do custo O(n) de Conversores. Mas o Conversor "entende um
**sistema processual**", e o número de sistemas distintos é da ordem de 14–36, não 217 (um mesmo
sistema, ex. PJe, gera muitas fontes em muitos tribunais). O custo de manutenção de Conversor
escala com **tipos de sistema**, não com fontes. Misturei as duas métricas. O fail point continua
válido, mas a evidência citada é a errada.

**4.4 Oscilação 91/92/93 tribunais não explicada.** Uso "91" (API), "92" (Codex jun/2023) e "93"
(Codex ago/2024) de forma quase intercambiável. São coisas distintas: cobertura da **API Pública**
(91 índices) ≠ tribunais **integrados ao Codex** (93). Um leitor atento tropeça. Precisa de uma
nota de uma linha separando os dois universos.

**4.5 "Co-controladoria" é leve sobre-leitura.** A Res. 647/2025 diz que o CNJ é controlador "sem
prejuízo da atribuição dos tribunais em relação aos dados por eles custodiados". Isso é uma
**controladoria em camadas por domínio**, não necessariamente "controladoria conjunta" no sentido
técnico da LGPD. Hedge interno ("controlador ou controlador conjunto") está certo, mas a manchete
"co-controladoria CNJ↔tribunais" arredonda demais. Precisar a redação.

**4.6 A moldura "epistêmico, não volumétrico" se contradiz.** O v2 é mais longo e mais denso que o
v1. Os ganhos epistêmicos são reais, mas também adicionei volume (detalhamento por etapa, tabela de
fail points expandida). Afirmar "não volumétrico" vende uma disciplina que o artefato não cumpriu
inteiramente. Honestidade: foi as duas coisas.

---

## 2. Os normativos estão corretamente vinculados?

Em geral **sim** — os vínculos núcleo estão certos e verificados: Res. 331 (DataJud/MTD art. 4º),
446 (Codex; desoneração art. 7º; saneamento art. 2º §2º), 462 (RPJ/GPJ; remessa art. 7º VII), 46
(TPU), 335 (PDPJ/PJe), 444 (BNP), 647/2025 (controladoria), Portaria 160 (API), CF art. 5º LX +
ADIs 4414/4638. Nenhum desses está mal-vinculado.

Problemas:

**2.1** Res. 334/2020 indevidamente podada (ver 4.1) — **reinserir** vinculada à Etapa 6.

**2.2 SIESPJ sem norma de origem.** Apoio-me em "SIESPJ" repetidamente (Base do Painel de
Estatísticas; CPGEEO supervisiona o SIESPJ) mas nunca cito as normas que o sustentam: **Res.
76/2009** (institui o SIESPJ) e **Res. 326/2020** (art. 9º — competência da CPGEEO de supervisionar
o SIESPJ). Lacuna de ancoragem onde há dependência.

**2.3 Regulamentação CGLGPD de 2025 sem número.** Cito "regulamentação interna CGLGPD 2025" para
sustentar o papel controlador/operador do CNJ, mas não a identifico por número. Pinar o ato
(é o que estabelece o CGLGPD e o papel de controlador/operador do CNJ).

**2.4 MNI sem norma.** Digo "MTD sobre o MNI 2.2.2" sem citar a Res. Conjunta CNJ/CNMP 03/2013
(alterada pela Res. 456/2022), que institui o Modelo Nacional de Interoperabilidade. Menor, mas é a
base formal do formato de ingestão.

**2.5 Nome do MTD ambíguo nas fontes.** As próprias fontes do CNJ alternam "Modelo de
**Transmissão** de Dados" (texto da Res. 331/446 e Wiki) e "Modelo de **Transferência** de Dados"
(contexto do Prêmio/MTD 1.1). Usei "Transmissão" (correto pela resolução), mas vale uma nota de que
o uso institucional oscila — senão um revisor do CNJ "corrige" achando que errei.

---

## 3. As camadas do blueprint estão completas?

As cinco camadas nominais existem, mas há buracos de cobertura:

**3.1 Falta a camada de Segurança da Informação — grave para um sistema com sigilo.** O blueprint
move dados de **segredo de justiça e sigilo médico** (o próprio CNJ diz isso), mas não há nenhuma
linha/processo de InfoSec nem o normativo correspondente: **ENSEC-PJ — Estratégia Nacional de
Segurança Cibernética do Poder Judiciário (Res. 396/2021)**. Auth de API, rotação de chave,
replicação de sigilo e auditoria de acesso aparecem dispersos em backstage, mas sem governança de
segurança como camada. Para esse domínio, isso não é detalhe — é uma camada inteira ausente.

**3.2 Observabilidade não está modelada como processo de bastidor.** Ela aparece só como fail point
(FP-6.3). Num AS-IS, monitoração/resposta a incidente/gates de qualidade em runtime são *backstage
real*, não só "o que falta". Hoje o blueprint não tem onde "mora" a operação do pipeline.

**3.3 Ciclo de vida/retenção foi perdido em relação ao original.** O documento original tinha
"gestão do ciclo de vida dos dados" (retenção/arquivamento/eliminação, com gancho LGPD). O v2
reduziu isso a um `[INF]` solto ("regras de retenção física não detalhadas"). É obrigação LGPD e
processo de backstage; sumir com ele foi regressão. Reinserir, ainda que como `[NORMA]`/`[INF]`.

**3.4 Custo/FinOps continua ausente.** Eu mesmo apontei isso na auditoria do documento original e
nunca trouxe. Compressão, volume de INSERT, custo de armazenamento de inteiro teor (texto puro de
bilhões de documentos) — é um eixo operacional real do data lake e segue fora.

**3.5 Frontstage estruturalmente incompleta** — metade vazia pelo problema multi-ator. Já assumido
na nota da seção 2; não é defeito novo, é a dívida estrutural conhecida.

---

## 1. O que ainda pode ser melhorado (síntese acionável)

Ordenado por severidade:

1. **Reinserir Res. 334/2020** vinculada à Etapa 6 e ao Comitê Consultivo (corrige 4.1/2.1).
2. **Adicionar camada/normativo de Segurança da Informação** (ENSEC-PJ, Res. 396/2021) — a maior
   lacuna de completude (3.1).
3. **Consertar a legenda de trajetória**: quarto estado `◇` novo/indeterminado; reclassificar
   FP-6.2 e FP-5.3 (4.2).
4. **Reinserir ciclo de vida/retenção** como processo de backstage (3.3).
5. **Corrigir a evidência de FP-1.1**: trocar "217 fontes" por "≈14–36 sistemas processuais
   distintos" como driver do custo de Conversor (4.3).
6. **Ancorar SIESPJ** (Res. 76/2009, 326/2020) e **pinar a regulamentação CGLGPD 2025** (2.2/2.3).
7. **Nota de uma linha** separando cobertura da API (91) de integração ao Codex (93) (4.4).
8. **Suavizar "co-controladoria"** para "controladoria em camadas por domínio" (4.5).
9. **Modelar observabilidade** como backstage, não só como fail point (3.2).
10. **Recalibrar a moldura**: assumir que o v2 foi epistêmico **e** volumétrico (4.6).

---

## Padrão que se repete (meta)

A primeira auditoria pegou stack chutada. A segunda pegou número errado e norma-como-prática. Esta
pega **inconsistência interna** (podar uma norma e usar o órgão dela) e **completude assimétrica**
(camada de segurança ausente num sistema de sigilo). A direção da degradação mudou: não é mais erro
de fato, é erro de **fechamento** — o documento ficou bom o suficiente para esconder que ainda tem
costura solta. É o estágio em que a revisão tem que ser mais chata, não menos. Próxima iteração: as
10 correções acima cabem num v3 sem reescrever a estrutura; nenhuma delas exige trocar a matriz por
blueprint-por-ator — essa segue sendo a decisão de fundo pendente (seção 7 do v2).