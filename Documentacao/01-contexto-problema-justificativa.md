# 01 - Contexto, problema e justificativa

## Contexto

O investimento em ações da B3 cresceu entre pessoas físicas, e muitos iniciantes procuram aprender análise fundamentalista: avaliar uma empresa pelos seus resultados, dividendos e valor patrimonial, em vez de olhar só o preço. Os dados necessários ficam espalhados em portais como Fundamentus, Status Invest e nos sites de Relações com Investidores das empresas, e a interpretação depende de conceitos como Preço Teto (método Bazin/Barsi), P/VP, P/L e Dividend Yield.

Ao mesmo tempo, a IA generativa passou a ser usada para explicar e resumir informações financeiras. Isso traz oportunidades (leitura de imagens, texto explicativo, narração em áudio) e riscos (respostas imprecisas, confundidas com recomendação de investimento, e envio de dados pessoais a serviços externos).

## Problema

Quem está começando precisa reunir indicadores de várias fontes, calcular métricas à mão e interpretar os resultados. Esse processo é demorado, sujeito a erros de digitação e de cálculo, e a interpretação costuma ser a parte mais difícil para quem está aprendendo. Além disso, faltam ferramentas educacionais que usem IA com transparência sobre seus limites, que protejam dados pessoais e que exijam a conferência humana dos números antes de qualquer conclusão.

## Objetivos

### Objetivo geral
Desenvolver um MVP web, executado no navegador, que apoie o aprendizado de análise fundamentalista de ações da B3 por meio de cálculos automáticos e de três serviços de IA integrados (visão, texto e voz), com controles éticos na interface.

### Objetivos específicos
* Calcular Preço Teto (DPA ÷ 6%), margem de segurança, P/VP, P/L e Dividend Yield a partir dos indicadores informados.
* Extrair indicadores de um print de tabela por meio de IA de visão e preencher os campos automaticamente.
* Gerar um parecer fundamentalista estruturado, com interpretação, justificativa dos selos, pontos fortes e riscos.
* Narrar o resumo executivo em áudio.
* Atribuir selos automáticos (dividendos, lucratividade, Preço Teto e desconto ou ágio patrimonial).
* Manter um histórico da sessão que permita rever análises sem novas chamadas à API.
* Aplicar controles éticos: aviso de isenção, recusa de pedidos fora do escopo, detecção de dados pessoais e revisão humana dos dados extraídos de imagem.
* Tratar erros de cada serviço de forma independente, mantendo os demais resultados visíveis.

## Justificativa

* **Educacional:** automatizar cálculos e explicar os resultados libera o estudante para entender os conceitos, em vez de gastar tempo com contas.
* **Técnica:** o projeto integra três tipos distintos de IA (visão computacional, modelo de linguagem e síntese de voz) em um fluxo único, com tratamento de falhas e modelos alternativos.
* **Ética e legal:** a ferramenta deixa claro que não oferece recomendação de compra ou venda e protege dados pessoais, em linha com a LGPD e com a regulação da CVM sobre recomendação de investimentos.
* **Acessibilidade e custo:** roda no navegador, sem instalação e sem servidor próprio, e usa a camada gratuita da Gemini API, com a chave fornecida pelo próprio usuário.

## Público-alvo

* **Principal:** investidores pessoa física iniciantes na B3.
* **Secundário:** estudantes de finanças, economia e áreas afins; professores e criadores de conteúdo de educação financeira.
