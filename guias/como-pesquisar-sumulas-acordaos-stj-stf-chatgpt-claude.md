# Súmulas e acórdãos do STJ e STF no ChatGPT e Claude

**Em resumo:** Aprenda a pesquisar súmulas e acórdãos do STJ e STF no ChatGPT e no Claude com 50M+ registros oficiais no Direito, prompts prontos e link do tribunal.

Você pede uma jurisprudência do STJ ao ChatGPT ou ao Claude para fechar uma apelação, e o texto vem impecável na forma, mas com um número de recurso que não abre em lugar nenhum ou uma súmula com palavras trocadas. Quando o prazo corre, descobrir na véspera do protocolo que a IA completou a resposta por probabilidade custa tempo e coloca a peça em risco.

A saída não é abandonar a IA que você já domina, nem gastar horas copiando julgados de abas diferentes. Conectando o **Elden** pelo protocolo MCP (`https://elden.com.br/mcp`), o próprio ChatGPT ou o Claude passam a consultar leis do Planalto e mais de **50 milhões de registros jurídicos oficiais (50M+)** do STF, do STJ e dos demais tribunais brasileiros antes de escrever uma única linha.

## Por que o ChatGPT e o Claude erram súmulas e acórdãos sem conector oficial?

Modelos generalistas como ChatGPT e Claude respondem por padrão a partir do treinamento estatístico ou de buscas genéricas na web, sem acesso estruturado aos repositórios do STF, do STJ e do Diário de Justiça Eletrônico Nacional (DJEN). Sem essa conexão, a IA tende a misturar teses antigas, inventar números de acórdãos plausíveis ou parafrasear súmulas vinculantes e enunciados fora da redação vigente.

Na prática forense, esse erro acontece por dois motivos simples. Primeiro, o treinamento de um modelo de linguagem tem data de corte e não acompanha a entrada diária de novos julgados nem a afetação recente de temas repetitivos. Segundo, mesmo quando o chat aciona uma busca comum na internet, ele costuma cair em portais secundários, resumos de terceiros ou páginas bloqueadas, sem conseguir ler a ementa oficial completa nem confirmar se o enunciado continua válido.

Quando o tema exige rigor técnico, como provar que uma câmara adotou certo entendimento ou demonstrar distinção entre o caso do cliente e um precedente do STJ, qualquer palavra alterada em uma súmula compromete a credibilidade da petição diante do juízo.

## Como funciona a pesquisa no STJ e no STF pelo conector Elden MCP?

O conector Elden MCP liga o ChatGPT ou o Claude diretamente a mais de **50 milhões de registros jurídicos oficiais (50M+)**, incluindo legislação do Planalto, súmulas, temas repetitivos, repercussão geral e acórdãos do STF, do STJ, dos TJs, dos TRFs e dos TRTs via DJEN. Cada resultado devolve o enunciado literal, os dados oficiais e o link direto do tribunal para conferência humana.

Em vez de depender da memória do modelo, a sua IA passa a acionar ferramentas próprias de pesquisa jurídica durante a conversa. No **Elden 1.2**, a busca opera em dois modos complementares: o modo **Normal**, pensado para fundamentação aprofundada de teses e peças, e o modo **Flash**, voltado para triagem rápida e checagens em sequência no meio da redação.

Se você quiser entender a lógica conceitual de como essa arquitetura transforma a precisão da resposta jurídica, vale conferir também o guia sobre [como deixar a IA mais inteligente no Direito e advocacia](https://elden.com.br/blog/como-deixar-ia-mais-inteligente-em-direito-brasileiro/).

| Critério na pesquisa | ChatGPT ou Claude isolados | ChatGPT ou Claude com Elden MCP |
| :--- | :--- | :--- |
| **Origem da resposta** | Memória de treino e busca web genérica | Fontes oficiais: Planalto, STF, STJ e DJEN (50M+ registros) |
| **Redação de súmulas** | Risco de paráfrase ou número trocado | Texto oficial conferido na fonte |
| **Temas repetitivos e RG** | Pode confundir número ou situação do tema | Consulta direta com status e enunciado |
| **Link para conferência** | Ausente ou aponta para blogs de terceiros | Link oficial do tribunal para leitura do voto |
| **Continuidade entre sessões** | Esquece preferências em cada nova aba | Memória jurídica e estilos próprios nos planos pagos |

## Como conectar o Elden ao Claude e ao ChatGPT em poucos minutos?

Para conectar o Elden, basta criar uma conta gratuita em `elden.com.br/criar-conta`, adicionar a URL `https://elden.com.br/mcp` na aba de conectores do Claude ou do ChatGPT na web e concluir a autorização OAuth em cerca de um minuto, sem cartão de crédito. No Claude, o conector funciona em todos os planos, inclusive no plano gratuito; no ChatGPT, a OpenAI exige os planos Pro, Business, Enterprise ou Edu na web.

O endereço do servidor MCP é o mesmo para qualquer cliente compatível, e o processo segue um roteiro curto:

1. **No Claude (recomendado para testar sem custo):** acesse [elden.com.br/criar-conta](https://elden.com.br/criar-conta?utm_source=github&utm_medium=readme&utm_campaign=guia-ia-juridica) e faça o login com Google ou link por e-mail. Em seguida, adicione o conector em um clique ou informe `https://elden.com.br/mcp` nas configurações de conectores do Claude e autorize o acesso OAuth.
2. **No ChatGPT (versão web):** para contas ChatGPT Pro, Business, Enterprise ou Edu, abra as configurações de conectores personalizados, cole `https://elden.com.br/mcp` e conclua o login OAuth. Quem usa ChatGPT Free ou Plus pode usar o mesmo login gratuito do Elden dentro do Claude sem pagar nada a mais.
3. **No Claude Code (terminal):** basta executar `claude mcp add --transport http elden https://elden.com.br/mcp` e concluir a autenticação no navegador.

Se preferir o passo a passo detalhado com telas e observações para Gemini e outros clientes compatíveis, veja o tutorial de [como configurar ChatGPT, Claude e Gemini com Elden no Direito](https://elden.com.br/blog/como-deixar-a-ia-mais-inteligente-chatgpt-claude-gemini/).

## Quais prompts copiar para pesquisar súmulas, temas e acórdãos sem invenções?

Os melhores prompts para pesquisar jurisprudência via MCP pedem explicitamente que a IA consulte o conector Elden antes de redigir, isole a tese jurídica sem nomes de partes, exija citação literal de súmulas e liste apenas decisões com link oficial retornado. Comandos objetivos evitam que o modelo misture suposições próprias com o material oficial capturado.

Abaixo estão três modelos prontos para copiar e adaptar ao seu caso concreto no chat:

### Prompt 1: Checar súmula e tema repetitivo antes de peticionar

```text
Antes de responder, use o conector do Elden para pesquisar no STJ e no STF:
- Tema: [descreva a tese jurídica, ex.: fraude bancária e fortuito interno]
Traga a redação literal da súmula ou do tema aplicável, a norma do Planalto relacionada
e apenas decisões retornadas com link oficial do tribunal. Não complete dados de memória.
```

### Prompt 2: Levantamento para contestação ou recurso

```text
Consulte o conector do Elden em busca de precedentes recentes do STJ e do TJSP sobre:
[descreva a questão jurídica em tese, sem nomes de partes ou dados pessoais].
Separe os resultados entre:
1) Súmulas ou temas vinculantes aplicáveis;
2) Acórdãos favoráveis à tese do autor;
3) Acórdãos favoráveis à tese da defesa, com link oficial de cada fonte.
```

### Prompt 3: Conferência rápida de citação antes do protocolo

```text
Verifique no conector do Elden se a súmula ou precedente abaixo existe com esta redação
e se continua vigente para este contexto:
"[cole o trecho ou referência da citação]"
Informe o texto oficial literal e o link do tribunal correspondente.
```

## Exemplo prático: como a pesquisa funciona em um caso de fraude bancária?

Em uma ação de indenização por fraude bancária ou golpe do Pix, o advogado precisa demonstrar quando o banco responde objetivamente pelos danos ao consumidor e quando a instituição tenta alegar culpa exclusiva da vítima. Em vez de pedir ao ChatGPT ou ao Claude que "criem uma fundamentação sobre fraude bancária", o pedido via Elden retorna a base normativa e sumular exata para o caso.

Na consulta real às fontes oficiais, a IA recebe o artigo 14 do Código de Defesa do Consumidor diretamente do Planalto, que estabelece a responsabilidade objetiva do fornecedor pela falha na prestação do serviço, somado à **Súmula 479 do STJ** com sua redação literal completa sobre o fortuito interno em fraudes e delitos praticados por terceiros em operações bancárias. Em seguida, busca acórdãos recentes publicados no DJEN e no STJ que aplicam ou distinguem esse entendimento conforme a conduta do correntista e a falha de segurança da instituição.

Para aprofundar a diferença entre usar apenas o resumo inicial e ler o voto completo antes de recorrer, confira também o guia sobre [ementa ou inteiro teor no Direito e risco na advocacia](https://elden.com.br/blog/ementa-ou-inteiro-teor-direito-advocacia/).

## Quais planos do Elden liberam ementas, inteiro teor e memória jurídica?

O Elden oferece o plano Grátis permanente (R$ 0, sem cartão) com buscas no modo Flash para leis, súmulas, temas e ementas com link oficial do tribunal, além dos planos Essencial (R$ 29,90/mês) e Profissional (R$ 69,90/mês) que liberam o modo Normal, leitura do inteiro teor na conversa, memória entre sessões e estilos próprios de escrita.

| Plano do Elden | Valor mensal | Modos disponíveis | O que entrega na conversa |
| :--- | :--- | :--- | :--- |
| **Grátis** | R$ 0 (permanente, sem cartão) | Flash | Leis do Planalto, súmulas, temas e ementas com link oficial |
| **Essencial** | R$ 29,90/mês | Normal + Flash | Inteiro teor das decisões, memória jurídica e 5 estilos próprios |
| **Profissional** | R$ 69,90/mês | Normal + Flash | Inteiro teor ampliado, memória ampliada e 20 estilos próprios |

Em qualquer faixa, inclusive no plano gratuito, o advogado mantém total controle sobre a revisão final: a ferramenta entrega o texto oficial e o link do tribunal, mas a leitura dos autos e a assinatura da peça seguem sob responsabilidade profissional, em linha com a Recomendação CFOAB nº 001/2024 (voltada especificamente à advocacia, ao lado da Resolução CNJ nº 615/2025, que rege os tribunais). Se quiser testar hoje na sua própria rotina, [crie sua conta gratuita](/criar-conta) e faça a primeira pesquisa direta no seu chat.

## Fontes verificadas

- [Página inicial do Elden (acervo 50M+ e modos Normal e Flash)](https://elden.com.br/)
- [Planos oficiais do Elden (Grátis, Essencial e Profissional)](https://elden.com.br/planos)
- [Cadastro gratuito com conexão OAuth sem cartão](https://elden.com.br/criar-conta?utm_source=github&utm_medium=readme&utm_campaign=guia-ia-juridica)
- [Guia oficial de conexão MCP no GitHub](https://github.com/magmonte/elden-mcp/blob/main/CONECTAR.md)
- [Preços oficiais do Claude (Anthropic)](https://claude.com/pricing)
- [Preços oficiais do ChatGPT (OpenAI)](https://chatgpt.com/pricing)
- [Súmula 479 do STJ e Código de Defesa do Consumidor (art. 14)](https://www.planalto.gov.br/ccivil_03/leis/l8078compilado.htm)

---
Publicado originalmente em [https://elden.com.br/blog/como-pesquisar-sumulas-acordaos-stj-stf-chatgpt-claude/](https://elden.com.br/blog/como-pesquisar-sumulas-acordaos-stj-stf-chatgpt-claude/?utm_source=github&utm_medium=readme&utm_campaign=guia-ia-juridica)
