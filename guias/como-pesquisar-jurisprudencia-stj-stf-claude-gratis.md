# Pesquisar STJ e STF no Claude grátis: guia para Direito

**Em resumo:** Aprenda a pesquisar jurisprudência do STJ e STF no Claude gratuito com link oficial. Passo a passo de dois minutos para Direito e advocacia via MCP.

## Dá para pesquisar jurisprudência do STJ e do STF no Claude sem pagar?

Sim. O Claude, assistente de inteligência artificial da Anthropic, permite conectar servidores remotos do Model Context Protocol (MCP) também no plano gratuito. Ligando o conector do Elden, o advogado consulta acórdãos do Supremo Tribunal Federal e do Superior Tribunal de Justiça com link oficial, sem assinatura do Claude e sem instalar programas.

O ponto central é a diferença entre lembrar e consultar. Sozinho, qualquer modelo de linguagem responde a partir do que aprendeu no treinamento, e isso inclui números de recurso que parecem verdadeiros e não existem. Com o conector, o Claude faz uma busca no acervo, recebe a ementa com órgão julgador, data e endereço do tribunal, e só então escreve a resposta.

Para o estudante de Direito, isso significa estudar súmulas e temas repetitivos com o texto integral ao lado. Para o advogado, significa chegar à petição com precedentes que podem ser abertos no site do tribunal antes de entrar na peça.

## Por que o Claude grátis aceita conectores MCP remotos?

O Model Context Protocol é um padrão aberto, criado pela Anthropic, que permite a um assistente de IA chamar ferramentas externas por uma URL. A central de ajuda do Claude informa que conectores personalizados com MCP remoto estão disponíveis para usuários dos planos Free, Pro, Max, Team e Enterprise, com limite de conectores no plano gratuito.

Na prática, o conector roda no servidor do Elden, e não no seu computador. Por isso não há instalação, terminal nem configuração de arquivo: basta colar o endereço `https://elden.com.br/mcp` na tela de conectores e autorizar o acesso. O mesmo vale para o Claude na web, no aplicativo de desktop e no celular, depois que a conexão é feita uma vez.

| O que você precisa | Claude sem conector | Claude grátis + Elden grátis |
|---|---|---|
| Custo mensal | R$ 0 | R$ 0 |
| Instalação no computador | Nenhuma | Nenhuma |
| Fonte da resposta | Memória do modelo | Acervo consultado na hora |
| Link oficial do tribunal | Não | Sim, em cada resultado |
| Decisões publicadas após o corte de treinamento | Não | Sim, via DJEN |

## O que o acervo do Elden cobre na pesquisa de jurisprudência?

O acervo do Elden reúne a legislação federal publicada no Portal da Legislação do Planalto, súmulas e temas de repercussão geral e de recursos repetitivos, e mais de 50 milhões de registros oficiais (incluindo acórdãos do STF, do STJ, dos Tribunais de Justiça e dos Tribunais Regionais Federais), coletados pelo Diário de Justiça Eletrônico Nacional (DJEN), mantido pelo Conselho Nacional de Justiça.

A busca foi ajustada para o texto jurídico brasileiro, encontrando decisões relevantes pelo sentido do pedido e trazendo os resultados mais pertinentes primeiro. Isso ajuda em consultas que misturam linguagem técnica e expressões do dia a dia forense, como "desconto indevido em benefício" ou "consignado sem autorização".

![Fluxo da pesquisa verificada no Claude grátis com o conector Elden MCP, do acervo STF, STJ, DJEN e Planalto até o link oficial do tribunal](../imagens/grafico-como-pesquisar-jurisprudencia-stj-stf-claude-gratis.png)

O teste público em [elden.com.br/benchmark](https://elden.com.br/benchmark), rodado em 06/09/2026 com o Claude Sonnet 5 sem acesso à internet nas duas condições, mostra o efeito da conexão:

| Tarefa avaliada (06/09/2026) | Claude Sonnet 5 sozinho | Claude Sonnet 5 + Elden MCP |
|---|---|---|
| Achar acórdãos reais (20 pedidos de 3 acórdãos) | 1 de 60 | 60 de 60 |
| Decisões de junho a setembro de 2026 | 0 de 20 | 16 de 20 |
| Conferir 20 citações (10 reais, 10 inventadas) | 1 de 20 | 19 de 20 |
| 46º Exame da OAB (1ª fase, gabarito FGV) | 72 de 80 | 77 de 80 |

## Passo 1: como criar a conta grátis permanente no Elden?

A conta grátis do Elden é criada em `https://elden.com.br/criar-conta?utm_source=github&utm_medium=readme&utm_campaign=guia-ia-juridica`, custa R$ 0 e não pede cartão de crédito. O plano não é um período de teste: não existe corte depois de 7 ou 14 dias, e o advogado ou estudante pode permanecer nele por tempo indeterminado, com janelas de uso renovadas a cada 5 horas e por semana.

1. Acesse [elden.com.br/criar-conta](https://elden.com.br/criar-conta?utm_source=github&utm_medium=readme&utm_campaign=guia-ia-juridica).
2. Entre com a conta Google ou peça o link de acesso por e-mail.
3. Confirme o e-mail. Não há cobrança, formulário de cartão nem escolha de plano nesta etapa.

O tratamento dos dados de cadastro está descrito na [política de privacidade](https://elden.com.br/privacidade). Vale ler antes de usar o conector com informações de clientes, junto com a Lei Geral de Proteção de Dados.

## Passo 2: como ligar o conector `https://elden.com.br/mcp` no Claude?

O conector do Elden é ligado no Claude em Configurações, na área de Conectores, com a opção de adicionar conector personalizado. O usuário informa um nome, como "Elden", e cola a URL `https://elden.com.br/mcp`. Em seguida, o Claude abre a tela de login do Elden para autorizar a conexão por OAuth, em um clique.

1. No Claude (web, desktop ou celular), abra **Configurações** e depois **Conectores**.
2. Clique em **Adicionar conector personalizado**.
3. Preencha o nome `Elden` e a URL `https://elden.com.br/mcp`.
4. Clique em **Conectar**. A janela de login do Elden abre automaticamente.

Se o seu plano gratuito do Claude já tiver outro conector personalizado ocupando o limite, remova o antigo ou troque por este. A documentação e os manifestos de conexão para outros clientes estão no repositório público do Elden no GitHub.

## Passo 3: o que significa autorizar a leitura no OAuth?

Autorizar a leitura no OAuth significa permitir que o Claude chame as ferramentas do Elden em seu nome, sem que você entregue senha ao Claude. A Anthropic recebe apenas um token de acesso, que pode ser revogado a qualquer momento nas configurações do Claude ou na sua conta do Elden, encerrando a conexão.

As ferramentas de pesquisa são de leitura: consultam leis, súmulas, temas e acórdãos e devolvem o resultado. As ferramentas de contexto guardam estilo de peça e anotações de memória apenas quando você pede. Na primeira consulta, o Claude pode perguntar se permite usar a ferramenta; escolha permitir sempre para esta conversa ou para todas, conforme sua preferência.

## Passo 4: como formular uma boa consulta de jurisprudência no Claude?

Uma boa consulta de jurisprudência no Claude com o conector Elden usa de 5 a 8 palavras técnicas que provavelmente aparecem na ementa, mais o tribunal onde a causa tramita. Termos como "repetição de indébito em dobro", "engano justificável" e "STJ" rendem resultados mais precisos do que perguntas longas e narrativas.

| Consulta fraca | Consulta forte |
|---|---|
| "Tem decisão boa sobre banco que descontou dinheiro do aposentado?" | "consignado não contratado desconto benefício INSS dano moral TJSP" |
| "O STF já falou de penhora de salário?" | "impenhorabilidade salário mitigação subsistência digna STJ" |
| "Me acha julgado sobre plano de saúde negando tratamento" | "rol ANS taxatividade mitigada cobertura tratamento STJ" |

Três hábitos ajudam:

- **Peça o tribunal da causa.** Se o processo corre no TJCE, inclua "TJCE" e depois peça também o entendimento do STJ, para comparar.
- **Peça súmula e tema antes do acórdão.** Precedente qualificado pesa mais que acórdão isolado de turma.
- **Peça o número e o link.** Um pedido como "liste número do processo, órgão julgador, data e link oficial" deixa a conferência mais rápida.

## Passo 5: por que abrir o link oficial do tribunal em cada resultado?

Abrir o link oficial do tribunal em cada resultado é a etapa que transforma uma resposta de IA em pesquisa verificada. O Conselho Federal da Ordem dos Advogados do Brasil recomenda supervisão humana sobre todo conteúdo gerado por IA, e o Conselho Nacional de Justiça disciplina o uso de IA no Judiciário pela Resolução 615/2025.

A ementa mostra o que foi decidido, mas nem sempre mostra por quê. Antes de citar, confira no site do tribunal: o número do processo, o órgão julgador, a data de julgamento, se a decisão ainda é a vigente e se os fatos se parecem com os do seu caso. Ementa não é inteiro teor, e trecho que você não leu não deve aparecer entre aspas na peça.

O cuidado não é teórico. A ConJur registrou em 2026 condenações de advogados por litigância de má-fé após petições com precedentes inventados por IA. O link oficial resolve o problema na origem: se ele não abre, a citação não entra.

## O que entra no plano Grátis do Elden e quando assinar o Essencial ou o Profissional?

O plano Grátis permanente do Elden inclui leis, súmulas, temas e ementas de acórdãos com link oficial, além de uso limitado da pesquisa aprofundada. O Essencial, a R$ 29,90 por mês, amplia a pesquisa e libera inteiro teor. O Profissional, a R$ 69,90 por mês, oferece pesquisa máxima e dossiê de precedentes para quem peticiona todos os dias.

| Recurso | Grátis (R$ 0) | Essencial (R$ 29,90/mês) | Profissional (R$ 69,90/mês) |
|---|---|---|---|
| Leis, súmulas e temas | Sim | Sim | Sim |
| Ementas com link oficial | Sim | Sim | Sim |
| Pesquisa aprofundada | Uso limitado | Pesquisa maior | Pesquisa máxima |
| Inteiro teor | Não | Sim | Sim |
| Volume de uso | Janelas de 5 horas e semanais | Ampliado, com adiantamento de uso para terminar uma peça | 5 vezes o uso |
| Estilos próprios de peça | Não | 5 estilos, inclusive via PDF | 20 estilos, inclusive via PDF |
| Memória de anotações | Não | Até 100 anotações | Até 5.000 anotações |
| Dossiê de precedentes | Não | Não | Sim |

Para estudar, preparar o Exame da OAB ou confirmar uma súmula antes de audiência, o Grátis costuma bastar. O Essencial faz sentido quando a ementa não é suficiente e você precisa ler o inteiro teor, ou quando quer que o Claude escreva no padrão das suas peças a partir de um PDF modelo. O adiantamento de uso ajuda no dia em que a janela acaba no meio de uma contestação.

O Profissional atende escritório com volume alto de peças, que precisa montar dossiê de precedentes por tese e guardar milhares de anotações de casos. Os valores e o detalhamento atualizado estão em [elden.com.br/planos](https://elden.com.br/planos).

## Quais cuidados de sigilo tomar ao pesquisar com IA?

O advogado que usa o Claude com o conector Elden continua responsável pelo sigilo profissional previsto no Estatuto da Advocacia (Lei 8.906/1994) e pela proteção de dados pessoais da Lei Geral de Proteção de Dados (Lei 13.709/2018). Para pesquisa de jurisprudência, raramente é preciso informar nome, CPF ou número de processo do cliente.

- Descreva a tese, não a pessoa: "consignado sem autorização em benefício de menor" funciona sem nome algum.
- Use a memória do conector para padrões de trabalho, não para dados sensíveis do cliente.
- Revise as configurações de privacidade do Claude e a [política de privacidade do Elden](https://elden.com.br/privacidade) antes de usar com informações reais.

## Perguntas frequentes sobre pesquisar jurisprudência no Claude grátis

As dúvidas mais comuns de advogados e estudantes sobre o Claude gratuito com o conector Elden tratam de custo, limites de uso, compatibilidade com outros assistentes e confiabilidade das citações. As respostas abaixo seguem a documentação do Elden e a central de ajuda da Anthropic, consultadas em 17/11/2026, e podem mudar se os planos forem alterados.

**Preciso pagar o Claude Pro para usar o conector?** Não. Conectores MCP remotos funcionam no plano gratuito do Claude, com limite de conectores personalizados.

**O Elden grátis expira?** Não. É permanente, sem cartão e sem cobrança automática.

**Funciona no ChatGPT?** Funciona em parte dos planos do ChatGPT, com restrições da OpenAI. No Claude, funciona em todos os planos.

**A IA pode errar mesmo com o conector?** Pode resumir mal ou escolher um precedente que não se encaixa nos fatos. Por isso o link oficial vem em cada resultado e a conferência humana continua obrigatória.

**Encontro decisões recentes?** Sim. O acervo recebe publicações do DJEN, o que inclui decisões posteriores ao corte de treinamento do modelo.

Para começar, crie a conta em [elden.com.br/criar-conta](https://elden.com.br/criar-conta?utm_source=github&utm_medium=readme&utm_campaign=guia-ia-juridica) e ligue `https://elden.com.br/mcp` no Claude. Se você também usa outros assistentes, confira [como pesquisar súmulas e acórdãos do STJ e STF no ChatGPT e Claude](https://elden.com.br/blog/como-pesquisar-sumulas-acordaos-stj-stf-chatgpt-claude/).

## Fontes

- Elden, criar conta: https://elden.com.br/criar-conta?utm_source=github&utm_medium=readme&utm_campaign=guia-ia-juridica
- Elden, planos: https://elden.com.br/planos
- Elden, benchmark público (06/09/2026): https://elden.com.br/benchmark
- Elden, política de privacidade: https://elden.com.br/privacidade
- Elden, conector MCP: https://elden.com.br/mcp
- Elden no GitHub (documentação do conector): https://github.com/magmonte/elden-mcp
- Model Context Protocol, documentação oficial: https://modelcontextprotocol.io
- Anthropic, conectores personalizados com MCP remoto: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp
- CFOAB, versão final da recomendação sobre uso de IA na prática jurídica: https://www.oab.org.br/noticia/62711/confira-versao-final-da-recomendacao-do-cfoab-sobre-o-uso-de-ia-na-pratica-juridica
- CNJ, Resolução 615/2025 (uso de IA no Judiciário): https://atos.cnj.jus.br/atos/detalhar/6001
- ConJur, má-fé em uso de IA e condenação de advogados: https://conjur.com.br/2026-mar-17/ma-fe-em-uso-de-ia-irrita-tribunais-e-leva-a-condenacao-de-advogados-2
- Planalto, Lei 8.906/1994 (Estatuto da Advocacia): https://www.planalto.gov.br/ccivil_03/leis/l8906.htm
- Planalto, Lei 13.709/2018 (LGPD): https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm

---
Publicado originalmente em [https://elden.com.br/blog/como-pesquisar-jurisprudencia-stj-stf-claude-gratis/](https://elden.com.br/blog/como-pesquisar-jurisprudencia-stj-stf-claude-gratis/?utm_source=github&utm_medium=readme&utm_campaign=guia-ia-juridica)
