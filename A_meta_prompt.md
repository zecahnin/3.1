# Meta-prompt: Service Blueprint AS-IS - Gestão de Dados do CNJ

## Contexto do Serviço
- **Serviço Público:** Gestão de Dados (Data Lake e Pipeline de Dados)
- **Órgão:** Conselho Nacional de Justiça (CNJ) / Programa Justiça 4.0
- **Canais de Atendimento:** 
  - Self-service digital: Portais DataJud, PDPJ-Br, painéis BI
  - API pública para desenvolvedores e pesquisadores
  - Integração máquina-a-máquina (M2M): Codex/MTD para backoffice

## O que é um Service Blueprint AS-IS
Mapeamento do serviço **como ele opera atualmente**, com suas camadas:

1. **Evidências físicas/digitais:** interfaces, documentos, telas que o usuário vê
2. **Jornada do cidadão (frontstage):** ações do usuário passo a passo (visível)
3. **Processos de linha de frente:** interações com atendentes/sistemas (semivisível)
4. **Processos de bastidor (backstage):** operações internas (invisível ao cidadão)
5. **Sistemas de suporte:** infraestrutura, ferramentas, normativos

## Instruções para o Assistente

Pesquise e estruture o Service Blueprint AS-IS do Data Lake do CNJ com base em:
- Resolução CNJ 331/2020 (DataJud e estatística nacional)
- Resolução CNJ 446/2022 (Codex e integração de dados)
- Resolução CNJ 332/2020 (Governança de IA)
- Resolução CNJ 462/2022 (GPJ/RPJ - pesquisas judiciárias)
- LGPD (Lei 13.709/2018)

## Formato de Saída Esperado

1. **Tabela Blueprint** com linhas = camadas, colunas = etapas (mínimo 5)
2. **Fail Points e Gargalos** identificados por etapa
3. **Normativos aplicáveis** mapeados
4. **Atores envolvidos** em cada etapa

## Critérios de Qualidade
- Baseado em documentação real do CNJ (não genérico)
- Mínimo 5 etapas na jornada
- Fail points específicos e acionáveis
- Camadas do blueprint claramente diferenciadas
