# Revisor B3 - Análise fundamentalista de ações da B3 com IA.

## Informações gerais

* **Disciplina:** TI II
* **Ano/Semestre:** 2026/2

## Alunos integrantes da equipe

* Gabriel Souza Salgado

## Professores responsáveis

* Sandro Jerônimo de Almeida

## Resumo

O Revisor B3 é uma aplicação web educacional que ajuda estudantes a avaliar ações da B3 com análise fundamentalista.

## Problema

Quem está começando a investir em ações costuma enfrentar um processo trabalhoso: reunir indicadores espalhados em diferentes portais, fazer cálculos como o Preço Teto, o P/VP e o P/L, e então interpretar o que os números significam. Esse caminho é demorado e sujeito a erros de digitação ou de cálculo, e a interpretação, que é a parte mais difícil para quem está aprendendo, raramente vem explicada de forma clara e acessível.

## Solução proposta

feito para quem está aprendendo a analisar ações da B3. O usuário informa os dados da ação ou envia um print, e o próprio site faz os cálculos principais, como o Preço Teto, o P/VP e o P/L. Em seguida, a inteligência artificial lê a imagem, escreve um parecer explicando os resultados e pode até narrar um resumo em áudio. Assim, o usuário ganha tempo e entende melhor os números. O site também avisa que não é recomendação de investimento, protege dados pessoais e pede que a pessoa confira os dados antes de seguir.

## Arquitetura da solução

1. Entrada e extração dos dados

O usuário acessa a aplicação no navegador e informa a chave de API da Gemini, que fica guardada só na sessão.
O usuário digita os indicadores da ação (ticker, cotação, Dividend Yield, P/L, P/VP, ROE e Dívida Líquida/EBITDA) ou envia um print de um portal como Fundamentus ou Status Invest.
Se enviar a imagem, a IA de visão computacional (Gemini multimodal) lê o print e preenche os campos automaticamente.
Antes de seguir, o usuário confirma que conferiu os números extraídos (revisão humana).
A aplicação verifica se há dados pessoais (CPF, e-mail, telefone, conta bancária) nos campos de texto e bloqueia o envio caso encontre.

2. Cálculo e processamento inteligente

O JavaScript, direto no navegador, calcula o DPA derivado (cotação × DY) e o Preço Teto pelo método Bazin/Barsi (DPA ÷ 6%).
Também calcula a margem de segurança, o P/VP e o P/L.
Um conjunto de regras de decisão interpreta os resultados e atribui os selos automáticos: pagadora de dividendos, lucrativa, abaixo ou acima do Preço Teto, e desconto ou ágio patrimonial.
Um filtro de escopo recusa pedidos fora da análise educacional, como garantia de lucro, manipulação de mercado e consultoria personalizada.
As métricas e os selos são enviados à IA de texto (LLM Gemini), que gera o parecer estruturado: interpretação do Preço Teto e do P/VP, justificativa dos selos, pontos fortes e riscos.
Não há backend: o navegador chama a Gemini API diretamente. Para cada serviço há modelos alternativos, que entram automaticamente se o principal estiver lento ou sobrecarregado.

3. Apresentação do resultado e histórico

A aplicação exibe os indicadores em um painel, com destaque para o Preço Teto, o P/VP e o Dividend Yield, junto com os selos coloridos.
O parecer em texto aparece logo abaixo.
A IA de síntese de voz (TTS) converte o resumo executivo em áudio, e o usuário o ouve em um player na própria página.
Cada serviço de IA tem carregamento e tratamento de erro próprios. Se um falhar, o app explica o motivo e os demais resultados continuam visíveis.
A análise é salva no histórico da sessão, e o usuário pode recarregar um ativo já analisado, com indicadores, parecer e áudio, sem nova chamada à API.
Um aviso permanente informa que o conteúdo é gerado por IA e não constitui recomendação de compra ou venda.

## Tecnologias utilizadas

* **Hardware:** 
* **Linguagens:** HTML, CSS e JavaScript
* **Frameworks/Bibliotecas:** Nenhum (JavaScript puro)
* **Ferramentas:** VS Code
  
## Instruções de utilização

1. Acessar a aplicação:
   abra o protótipo pelo navegador.
   
2. Configurar a chave de API:
  Gere uma chave gratuita em https://aistudio.google.com/apikey.
  Cole a chave no campo do topo da página.
  Clique em Salvar na sessão e depois em Testar conexão. A mensagem "Conexão OK" confirma que está funcionando.

3. Informar os dados da ação:
  Há duas formas:
  Por imagem: clique em "Escolher arquivo", selecione um print de indicadores (por exemplo, do Fundamentus ou do Status Invest) e clique em Ler dados da imagem. A IA preenche os campos. Confira os números com    a fonte e marque a caixa de revisão humana.
  Manualmente: preencha o ticker (por exemplo, BBAS3), a cotação, o Dividend Yield, o P/L, o P/VP e, se quiser, ROE, Dívida Líquida/EBITDA, LPA e VPA.
  Não digite dados pessoais (CPF, e-mail, telefone ou conta bancária) no campo de observações, porque o app bloqueia o envio.

4. Ver os indicadores
Os cálculos aparecem automaticamente: Preço Teto, margem de segurança, P/VP, P/L e Dividend Yield, junto com os selos coloridos.

5. Gerar o parecer:
Clique em Gerar parecer. A IA escreve a interpretação, a justificativa dos selos, os pontos fortes e os riscos. Pedidos fora do escopo educacional, como garantia de lucro, são recusados.

6. Ouvir o resumo:
Clique em Ouvir Resumo Executivo para gerar o áudio e use o player para ouvi-lo.

7. Usar o histórico:
Cada análise é salva na barra lateral. Clique em um ticker para recarregar indicadores, parecer e áudio sem nova chamada à API. O botão Limpar histórico apaga tudo.

## Estrutura do repositório

* **`/Codigo`** — Firmware, aplicações, scripts, simulações, testes e demais arquivos necessários para executar ou reproduzir a solução. Organize esta pasta conforme as exigências da disciplina e a natureza do projeto.
* **`/Hardware`** — Esquemáticos, PCBs, lista de materiais (BOM), datasheets e mecânica. *(Apague esta pasta se o projeto não envolver hardware.)*
* **`/Documentacao`** — Relatórios, requisitos, arquitetura, testes e documentação técnica.
* **`/Artefatos`** — Atas, canvas, diagramas, protótipos, especificações e demais artefatos produzidos.
* **`/Divulgacao`** — Apresentações, vídeos, fotos e materiais de divulgação.
