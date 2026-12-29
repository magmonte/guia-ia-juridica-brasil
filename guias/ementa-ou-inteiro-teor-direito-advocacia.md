# Ementa ou inteiro teor no Direito e risco na advocacia

**Em resumo:** Saiba quando a ementa basta para triagem e quando o inteiro teor é obrigatório no Direito pelo art. 489 do CPC para evitar citações frágeis com IA.

Na revisão de uma contestação ou de um recurso, a diferença entre um precedente que sustenta o pedido e uma armadilha processual quase nunca aparece nas cinco primeiras linhas da pesquisa. Quando a inteligência artificial ou o advogado cola apenas a ementa retirada de um buscador, o texto pode esconder um voto vencido que prevaleceu em parte, uma questão preliminar que impediu o exame do mérito ou uma ressalva fática incompatível com os autos.

## O que a ementa mostra e o que fica escondido no voto?

A ementa é uma síntese editorial redigida para catalogar o julgado nos repositórios dos tribunais, enquanto o inteiro teor reúne relatório, fundamentação completa e dispositivo. Para o advogado brasileiro que pesquisa decisões do STJ, STF, TJs ou TRFs com apoio de IA, confiar só na ementa aumenta o risco de distinção fática equivocada e citação incompleta.

Três elementos essenciais só existem no corpo integral da decisão:

- **Relatório:** fixa a cronologia, quem recorreu, quais provas foram produzidas e qual era exatamente o pedido originário.
- **Voto condutor e votos divergentes:** revelam a *ratio decidendi* real (os fundamentos determinantes), eventuais argumentos laterais (*obiter dictum*) e limites impostos pela turma ou câmara.
- **Dispositivo:** declara o resultado jurídico vinculante, inclusive sucumbência, honorários recursais, modulação ou conversão em diligência.

Um exemplo recorrente ocorre no Superior Tribunal de Justiça (STJ) e nos Tribunais de Justiça estaduais: a ementa estadual afirma que houve "culpa exclusiva do consumidor" por ausência de falha sistêmica, mas o relatório e o dispositivo da decisão superior subsequente reformam o julgado ao constatar que o contato fraudulento partiu de telefone institucional vinculado ao banco. Quem lê só a síntese do tribunal de origem extrai exatamente a conclusão oposta ao resultado final do processo.

## O que o CPC exige quando você cita precedentes ou súmulas?

O Código de Processo Civil (Lei nº 13.105/2015) proíbe decisões baseadas na simples invocação genérica de enunciados ou julgados sem demonstração dos fundamentos determinantes. Pelos artigos 489, § 1º, incisos V e VI, e 927 do CPC, juízes e tribunais precisam confrontar o caso concreto com a razão de decidir do precedente invocado.

Na prática forense, essa exigência pesa sobre quem peticiona antes mesmo da sentença:

1. **Art. 489, § 1º, V, do CPC:** não se considera fundamentada a decisão que se limita a invocar precedente ou súmula sem identificar seus fundamentos determinantes nem provar que o caso sob julgamento a eles se ajusta.
2. **Art. 489, § 1º, VI, do CPC:** exige demonstração concreta de distinção (*distinguishing*) ou superação quando se deixa de seguir precedente invocado pela parte.
3. **Art. 1.022, parágrafo único, I e II, do CPC:** sujeita a embargos de declaração o julgado que silencia sobre tese firmada em repetitivo, IAC ou incide nos vícios do art. 489, § 1º.

Como não há como extrair fundamentos determinantes nem construir *distinguishing* sério a partir de uma frase solta de ementa, a leitura do inteiro teor deixou de ser perfeccionismo acadêmico para se tornar requisito técnico de peticionamento. Para o passo a passo completo de auditoria documental, veja também [como conferir citação de acórdão com IA sem alucinação](https://elden.com.br/blog/como-conferir-citacao-de-acordao-com-ia-sem-alucinacao/).

## Quando a ementa basta e quando o inteiro teor é obrigatório?

A ementa é suficiente na etapa de triagem temática para mapear tendências de câmaras ou identificar números de processo e links oficiais. Já a leitura do inteiro teor torna-se obrigatória sempre que a decisão for transcrita em peça processual, usada para rebater precedente da parte contrária ou aplicada para sustentar distinção fática em recurso.

| Situação na rotina do escritório | Ementa basta? | O que precisa conferir no inteiro teor |
| :--- | :--- | :--- |
| Mapeamento inicial de tese no tribunal | **Sim** (triagem rápida) | Confirmar apenas se o assunto e a data são atuais |
| Escolher entre 20 acórdãos parecidos | **Sim** (filtro) | Abrir os 2 ou 3 finalistas antes de redigir |
| Transcrever trecho de voto na petição | **Não** | Trecho exato no voto vencedor e página/item oficial |
| Demonstrar *distinguishing* (art. 489, § 1º, VI, CPC) | **Não** | Fatos do relatório que divergem do caso do seu cliente |
| Conferir se é acórdão ou decisão monocrática | **Não** | Cabeçalho, órgão julgador e fecho decisório completo |
| Analisar condenação em honorários, multa ou sucumbência | **Não** | Dispositivo final integral |

## Como a IA erra ao trabalhar só com a ementa sem o inteiro teor?

Modelos de linguagem como Claude, ChatGPT e Gemini completam lacunas contextuais por probabilidade estatística quando recebem apenas resumos curtos sem acesso ao voto completo. Sem o inteiro teor, a IA tende a extrapolar uma regra geral da ementa para o seu caso, misturar fundamentos do voto vencido ou confundir decisão monocrática com colegiada.

Esse risco tem duas camadas distintas no fluxo jurídico:

- **Sem base oficial conectada:** o modelo sequer sabe se o número do processo existe. No benchmark público do Elden realizado em 06/09/2026 (veja [os resultados detalhados no Benchmark](/benchmark)), o Claude Sonnet 5 sem ferramenta entregou apenas 1 acórdão real em 60 pedidos e acertou 0 de 20 perguntas sobre decisões de 2026; conectado ao conector MCP jurídico, passou para 60/60 e 16/20.
- **Com base conectada, mas parando na ementa:** a existência do processo e o link oficial ficam garantidos, porém a IA ainda precisa confirmar se a moldura fática do relatório coincide com a do processo em curso. Mesmo modelos de busca jurídica especializados (como o [Elden V1.0 em Direito brasileiro](https://elden.com.br/blog/elden-v1-lancamento-ia-juridica-direito-brasileiro/)) existem para ranquear e recuperar o documento certo com precisão, deixando para o advogado e para o texto integral do voto a palavra final sobre a aplicação ao caso.

## Como usar ementa e inteiro teor no Elden sem desperdiçar consultas?

No Elden, você combina triagem por ementa na busca gratuita com leitura sob demanda do inteiro teor para os precedentes escolhidos nos planos pagos. O plano Grátis permanente (R$ 0, sem cartão) mostra ementas, órgãos e links dos tribunais, enquanto Essencial (R$ 29,90/mês) e Profissional (R$ 69,90/mês) abrem o voto completo na conversa.

Um método prático em duas etapas economiza tempo e tokens no escritório:

1. **Etapa 1 (triagem em massa):** peça à IA conectada ao Elden para localizar até 5 precedentes no tribunal da causa, devolvendo número CNJ, data, resumo da ementa e link oficial.
2. **Etapa 2 (auditoria de inteiro teor):** escolha apenas os 1 ou 2 julgados mais aderentes e peça a abertura do inteiro teor (`abrir_inteiro_teor`) para conferir relatório, fundamentação do voto e dispositivo antes de redigir.

Prompt pronto para copiar e usar no Claude ou ChatGPT com o Elden conectado (veja também [como pesquisar STJ e STF no Claude grátis](https://elden.com.br/blog/como-pesquisar-jurisprudencia-stj-stf-claude-gratis/)):

```text
Pesquise no Elden precedentes do [SIGLA DO TRIBUNAL, ex.: TJSP ou STJ] sobre [TEMA EM 5 A 8 PALAVRAS].
Etapa 1: Liste até 3 acórdãos mais recentes com número CNJ, órgão julgador, data, resumo fiel da ementa e link oficial no tribunal.
Etapa 2: Para o precedente mais próximo do caso abaixo, abra o inteiro teor completo e me responda com base estrita no texto lido: (a) quais fatos constaram no relatório, (b) qual foi a razão de decidir do voto vencedor e (c) houve alguma ressalva ou limitação no dispositivo? Não cite nenhum trecho sem tê-lo lido no inteiro teor.
```

> A ementa orienta onde buscar; o inteiro teor decide se o precedente sustenta ou derruba a sua tese diante do juiz.

Para ativar o conector na sua conta sem cartão de crédito e começar a conferir ementas e dispositivos na fonte, acesse [a página de criação de conta](/criar-conta) ou compare os recursos em [Planos do Elden](/planos).

## Fontes verificadas

- Código de Processo Civil (Lei nº 13.105/2015), arts. 489, 927 e 1.022 (Portal da Legislação do Planalto): https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2015/lei/l13105.htm
- Recomendação CFOAB nº 001/2024 e Resolução CNJ nº 615/2025 (diretrizes de conferência e supervisão humana em IA jurídica), artigos dedicados no blog: https://elden.com.br/blog/oab-recomendacoes-para-uso-de-ia/ e https://elden.com.br/blog/cnj-resolucao-615-ia-no-judiciario/
- Benchmark público Elden (06/09/2026), metodologia e placares comparativos: https://elden.com.br/benchmark
- Planos públicos do Elden (Grátis permanente, Essencial e Profissional): https://elden.com.br/planos

---
Publicado originalmente em [https://elden.com.br/blog/ementa-ou-inteiro-teor-direito-advocacia/](https://elden.com.br/blog/ementa-ou-inteiro-teor-direito-advocacia/?utm_source=github&utm_medium=readme&utm_campaign=guia-ia-juridica)
