# Como conferir citação de acórdão com IA sem alucinação

**Em resumo:** Evite multas no Direito e na advocacia: siga o checklist em quatro etapas para conferir número, órgão, data e link oficial de acórdãos gerados por IA.

## Por que o ChatGPT e o Claude inventam número de REsp, súmula e relator?

Modelos de linguagem como o Claude, da Anthropic, e o ChatGPT, da OpenAI, geram texto por probabilidade estatística e, sem um conector externo, não consultam o Superior Tribunal de Justiça (STJ) nem o Supremo Tribunal Federal (STF). Por isso produzem números de Recurso Especial, súmulas e nomes de relatores que parecem corretos, mas não existem.

O padrão da alucinação jurídica é previsível. A IA conhece o formato de uma citação (classe, número, relator, turma, data de julgamento, data de publicação) e preenche cada campo com o valor mais provável, e não com o valor real. O resultado costuma ter quatro formas:

- **Número inexistente:** um "REsp 1.8xx.xxx/SP" plausível que não corresponde a nenhum processo.
- **Número real, conteúdo trocado:** o processo existe, mas trata de outro assunto ou chegou à conclusão oposta.
- **Súmula cancelada ou com texto alterado:** o enunciado é citado como vigente ou com redação diferente da oficial.
- **Relator, turma ou data errados:** o acórdão existe, mas a autoria e o órgão julgador foram trocados.

Quanto mais recente a decisão, maior o problema: tudo o que foi julgado depois da data de corte do treinamento do modelo simplesmente não existe para ele.

## Quantas citações a IA pura acerta numa conferência real?

No benchmark público do Elden, rodado em 06/09/2026 com o Claude Sonnet 5 sem acesso à internet nas duas condições, o modelo sozinho conferiu certo 1 de 20 citações (10 reais e 10 inventadas). Com o conector Elden MCP ligado à base oficial, o mesmo modelo conferiu certo 19 de 20 citações.

![Gráfico comparando acertos do Claude Sonnet 5 sozinho e com o Elden MCP no benchmark público de 06/09/2026: 1 de 20 contra 19 de 20 na conferência de citações](../imagens/grafico-como-conferir-citacao-de-acordao-com-ia-sem-alucinacao.png)

| Tarefa do benchmark (06/09/2026) | Claude Sonnet 5 sozinho | Claude Sonnet 5 + Elden MCP |
| :--- | :--- | :--- |
| Conferir 20 citações (10 reais, 10 inventadas) | 1 de 20 conferidas certo | **19 de 20** conferidas certo |
| Achar acórdãos reais (20 pedidos de 3 acórdãos) | 1 de 60 acórdãos reais | **60 de 60** acórdãos reais |
| Decisões de junho a setembro de 2026 (pós-corte) | 0 de 20 respostas certas | **16 de 20** respostas certas |

O dado mais relevante para quem vai protocolar é a primeira linha. Pedir à própria IA que "confira se a citação existe" não resolve: sem a base oficial, ela tende a confirmar a citação inventada com a mesma segurança com que a criou. A metodologia e os resultados completos estão em [elden.com.br/benchmark](https://elden.com.br/benchmark).

## O que acontece com o advogado que protocola jurisprudência inventada por IA?

Segundo reportagem da revista Consultor Jurídico (ConJur) de 17/03/2026, o Tribunal Superior Eleitoral (TSE) e o Superior Tribunal de Justiça (STJ) já aplicaram multas por litigância de má-fé, com base no artigo 81, inciso II, do Código de Processo Civil (CPC), e enviaram ofícios à Ordem dos Advogados do Brasil (OAB) por precedentes inexistentes.

| Tribunal | O que foi decidido (segundo a ConJur) |
| :--- | :--- |
| TSE | Ao menos nove condenações desde 2025, multas de até cinco salários mínimos (R$ 8,1 mil em 2026) e, em cinco casos, ofício ao Ministério Público Eleitoral |
| TSE | Alegação de "erro material involuntário" por confiar na ferramenta não afastou a multa |
| STJ | Multa de um salário mínimo por citar súmula já cancelada e com texto alterado |
| STJ | Multa de 10% sobre o valor atualizado da causa e ofício à OAB do Distrito Federal após admissão de trechos inexistentes gerados por IA |

A multa recai sobre a parte, e não sobre o advogado, o que agrava o problema na relação com o cliente. No TSE, o recurso do próprio advogado contra a multa imposta à parte não foi conhecido por falta de legitimidade. A reportagem também registra decisões no Tribunal Superior do Trabalho (TST), em Tribunais Regionais do Trabalho e na Justiça estadual.

## O que dizem a Recomendação CFOAB nº 001/2024 e a Resolução CNJ nº 615/2025?

A Recomendação nº 001/2024 do Conselho Federal da Ordem dos Advogados do Brasil (CFOAB) atribui ao advogado a responsabilidade técnica integral pelo conteúdo protocolado com apoio de IA. A Resolução nº 615/2025 do Conselho Nacional de Justiça (CNJ) regula a IA no Judiciário e reforça transparência, auditabilidade e supervisão humana sobre as fontes.

Na prática, as duas normas apontam para o mesmo dever: a IA pode pesquisar e redigir, mas quem assina responde pela existência e pela pertinência de cada precedente citado. Nos votos relatados pela ConJur, o ministro do STJ afirmou que a IA deve ser encarada como ferramenta complementar, e não substitutiva da análise técnica, e que é fundamental "sempre revisar e validar as informações geradas". O texto da recomendação está no [portal da OAB](https://www.oab.org.br/noticia/62711/confira-versao-final-da-recomendacao-do-cfoab-sobre-o-uso-de-ia-na-pratica-juridica) e a resolução no [portal de atos do CNJ](https://atos.cnj.jus.br/atos/detalhar/6001).

## Como conferir uma citação de acórdão em 4 etapas antes de protocolar?

A conferência de uma citação de acórdão gerada por inteligência artificial segue quatro etapas: confirmar que o número do processo ou da súmula existe na base oficial, conferir tribunal, órgão julgador e data, verificar se a ementa ou o voto sustenta a tese e abrir o link oficial do tribunal na fonte.

### Etapa 1: o número existe na base oficial?

Pesquise o número exato (REsp, AREsp, AgInt, RE, ARE, HC, súmula ou tema) na consulta processual ou de jurisprudência do próprio tribunal. Para súmulas, confira também se o enunciado não foi cancelado nem alterado: foi exatamente esse o erro punido com multa no STJ. Número que não aparece na base oficial não entra na peça.

### Etapa 2: tribunal, órgão julgador e data batem?

Com o processo localizado, compare cada campo da citação: tribunal, turma ou seção, relator, data do julgamento e data da publicação. A IA erra com frequência o relator e a turma de acórdãos reais. Um campo divergente já é motivo para corrigir a citação inteira a partir da fonte.

### Etapa 3: a ementa ou o voto sustenta a tese (pertinência)?

Um acórdão real pode ter sido citado para uma tese que ele não sustenta. Leia a ementa e, sempre que possível, o inteiro teor, e confira se a razão de decidir trata da mesma questão jurídica do seu caso. Transcreva apenas o texto que você efetivamente leu, sem atribuir à ementa fundamentos que estão só no resumo da IA.

### Etapa 4: o link oficial do tribunal abre e confere?

Abra o link do tribunal (portal de jurisprudência do STJ, do STF ou do tribunal de origem) e mantenha a URL junto da citação no rascunho. É a prova de que a conferência foi feita na fonte primária, e não em repositório secundário, blog ou resposta do chat.

| Etapa | Pergunta de controle | Erro típico da IA que ela pega |
| :--- | :--- | :--- |
| 1. Existência | O número existe na base oficial? | REsp, AREsp ou súmula inventados; súmula cancelada |
| 2. Órgão e data | Tribunal, turma, relator e datas conferem? | Relator ou turma trocados; data inventada |
| 3. Pertinência | A ementa ou o voto sustenta a tese? | Acórdão real citado para tese oposta |
| 4. Link oficial | O link do tribunal abre e mostra o mesmo texto? | Citação copiada de fonte secundária |

## Como automatizar a pré-conferência de citações no Claude ou no ChatGPT?

O Elden é um conector MCP (Model Context Protocol) no endereço `https://elden.com.br/mcp` que liga o Claude, da Anthropic, e o ChatGPT, da OpenAI, a leis do Planalto, súmulas, temas e acórdãos do STF, do STJ e de outros tribunais, devolvendo número exato e link oficial para a pré-conferência.

Com o conector ligado, a IA deixa de responder de memória e passa a consultar a base antes de afirmar que uma citação existe. Um fluxo prático para a pré-conferência:

1. Cole no chat a lista de precedentes da minuta e peça: "confira cada citação no Elden e marque as que não foram encontradas".
2. A IA chama a ferramenta `pesquisa_juridica`, que pesquisa e confere numa só chamada e devolve ementa, órgão julgador e link do tribunal.
3. Para citações de transcrição literal, os planos pagos usam `conferir_transcricao` para comparar o trecho citado com o texto da fonte.
4. Você abre os links oficiais devolvidos (etapa 4) e decide o que fica na peça.

A automação cobre bem as etapas 1 e 2 e acelera a 3, mas não substitui a leitura humana da pertinência nem a abertura do link oficial. A conexão leva cerca de dois minutos pelo [cadastro gratuito](https://elden.com.br/criar-conta?utm_source=github&utm_medium=readme&utm_campaign=guia-ia-juridica). No Claude, funciona em todos os planos, inclusive no gratuito; no ChatGPT, exige assinatura Pro, Business, Enterprise ou Edu na versão web.

Quanto ao sigilo, o servidor do Elden recebe apenas os termos de pesquisa e os números consultados; autos e anexos ficam no provedor de IA escolhido pelo advogado. Os detalhes estão na [Política de Privacidade](https://elden.com.br/privacidade).

## Qual plano do Elden atende a conferência de citações do escritório?

O Elden oferece o plano Grátis permanente (R$ 0, sem cartão), o Essencial (R$ 29,90 por mês, com conferência completa e 5 estilos próprios, inclusive criados a partir de PDF) e o Profissional (R$ 69,90 por mês, com pesquisa máxima e 5 vezes o uso do Essencial). Todos são mensais, sem fidelidade.

| Recurso | Grátis | Essencial | Profissional |
| :--- | :--- | :--- | :--- |
| Preço | R$ 0, permanente e sem cartão | R$ 29,90/mês | R$ 69,90/mês |
| Pesquisa e existência da citação | Sim, até 3 resultados por busca | Sim, até 8 resultados por busca | Pesquisa máxima, até 15 resultados por busca |
| Conferência completa (inteiro teor e transcrição) | Link oficial para abrir no tribunal | Sim, na conversa | Sim, na conversa |
| Estilos de escrita próprios | 1 estilo padrão | 5 estilos, inclusive via PDF | 20 estilos |
| Volume de uso | Janelas de 5 horas | Cota do plano | 5 vezes o uso do Essencial |
| Perfil indicado | Teste e conferência pontual | Advogado que protocola toda semana | Escritório com volume alto de peças |

Para quem confere poucas citações por semana, o plano Grátis já permite a etapa de existência com link oficial. Quem protocola com frequência e precisa de inteiro teor e conferência de transcrição dentro da conversa tende a ficar no Essencial; escritórios com muitas peças simultâneas, no Profissional. A tabela atualizada está em [elden.com.br/planos](https://elden.com.br/planos).

## Perguntas frequentes sobre conferência de citação com IA

As dúvidas mais comuns de advogados sobre conferência de citação de acórdão com inteligência artificial envolvem três pontos: se basta pedir à própria IA que confira, se o conector dispensa a leitura do inteiro teor e quem responde perante o tribunal pela citação inexistente. As respostas abaixo seguem as fontes oficiais citadas neste artigo.

**Basta pedir ao ChatGPT ou ao Claude que confira a própria citação?** Não. Sem base oficial, o modelo tende a confirmar o que inventou. No benchmark do Elden, o Claude Sonnet 5 sozinho acertou 1 de 20 conferências.

**Com o Elden ligado, posso protocolar sem abrir o acórdão?** Não. O conector reduz o trabalho de localizar e conferir número, órgão e data, mas a pertinência da tese e a abertura do link oficial continuam com o advogado, como exigem a Recomendação CFOAB nº 001/2024 e a Resolução CNJ nº 615/2025.

**Quem paga a multa por precedente inexistente?** Segundo a ConJur, a multa por litigância de má-fé recai sobre a parte, e os autos costumam ser enviados à seccional da OAB do advogado.

Leia também o levantamento sobre [tribunais e citações inventadas por IA](https://elden.com.br/blog/tribunais-e-citacoes-inventadas-por-ia/) e o guia sobre [ementa ou inteiro teor: o que a IA pode concluir](https://elden.com.br/blog/ementa-ou-inteiro-teor-direito-advocacia/).

## Fontes

- ConJur, "Má-fé em uso de IA irrita tribunais e leva à condenação de advogados" (17/03/2026): https://conjur.com.br/2026-mar-17/ma-fe-em-uso-de-ia-irrita-tribunais-e-leva-a-condenacao-de-advogados-2
- CFOAB, Recomendação nº 001/2024 sobre uso de IA na prática jurídica: https://www.oab.org.br/noticia/62711/confira-versao-final-da-recomendacao-do-cfoab-sobre-o-uso-de-ia-na-pratica-juridica
- CNJ, Resolução nº 615/2025: https://atos.cnj.jus.br/atos/detalhar/6001
- Planalto, Código de Processo Civil (Lei nº 13.105/2015): https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2015/lei/l13105.htm
- Elden, benchmark público (06/09/2026): https://elden.com.br/benchmark
- Elden, planos: https://elden.com.br/planos
- Elden, criar conta: https://elden.com.br/criar-conta?utm_source=github&utm_medium=readme&utm_campaign=guia-ia-juridica
- Elden, Política de Privacidade: https://elden.com.br/privacidade
- Elden, endereço do conector MCP: https://elden.com.br/mcp
- Model Context Protocol, especificação oficial: https://modelcontextprotocol.io

---
Publicado originalmente em [https://elden.com.br/blog/como-conferir-citacao-de-acordao-com-ia-sem-alucinacao/](https://elden.com.br/blog/como-conferir-citacao-de-acordao-com-ia-sem-alucinacao/?utm_source=github&utm_medium=readme&utm_campaign=guia-ia-juridica)
