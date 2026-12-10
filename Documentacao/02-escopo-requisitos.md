# 02 - Escopo e requisitos

## Escopo da solução

### Dentro do escopo
* Aplicação web de página única (HTML, CSS e JavaScript puro), sem backend e sem etapa de compilação.
* Configuração da chave da Gemini API na própria página, com teste de conexão e botão para limpá-la.
* Entrada de dados por digitação ou por upload de print, com leitura por IA de visão.
* Cálculos: DPA derivado, Preço Teto, margem de segurança, P/VP, P/L, LPA e VPA derivados.
* Selos automáticos e parecer em texto gerado por LLM.
* Resumo executivo em áudio, com player na página.
* Histórico da sessão e controles éticos.

### Fora do escopo
* Recomendação de compra ou venda, previsão de preços ou garantia de resultados.
* Consultoria financeira personalizada e análise de carteira.
* Busca automática de cotações e demonstrativos em APIs de mercado (os dados vêm do usuário ou de prints).
* Análise do histórico anual de dividendos e lucros (os selos usam os indicadores atuais, DY e P/L).
* Contas de usuário, banco de dados e servidor próprio.
* Ativos fora da B3.

## Requisitos funcionais

| ID | Requisito |
|----|-----------|
| RF01 | O sistema deve permitir informar, testar e limpar a chave de API, mantendo-a apenas na sessão do navegador. |
| RF02 | O sistema deve receber ticker, cotação, Dividend Yield, P/L, P/VP, ROE, Dív. Líquida/EBITDA, LPA e VPA (os dois últimos opcionais). |
| RF03 | O sistema deve calcular o DPA como cotação × DY, o Preço Teto como DPA ÷ 6% e a margem de segurança em relação à cotação. |
| RF04 | O sistema deve exibir P/VP e P/L, informados ou calculados a partir de VPA e LPA. |
| RF05 | O sistema deve atribuir selos automáticos: pagadora de dividendos, lucrativa ou com alerta de prejuízo, abaixo ou acima do Preço Teto e desconto ou ágio patrimonial. |
| RF06 | O sistema deve extrair indicadores de uma imagem enviada pelo usuário e preencher os campos (Serviço 1, visão). |
| RF07 | O sistema deve gerar um parecer estruturado com interpretação, justificativa dos selos, pontos fortes e riscos (Serviço 2, texto). |
| RF08 | O sistema deve gerar um resumo executivo em áudio e exibi-lo em um player (Serviço 3, voz). |
| RF09 | O sistema deve guardar as análises da sessão e permitir recarregá-las sem nova chamada à API, além de limpar o histórico. |
| RF10 | O sistema deve exibir um aviso permanente de que o conteúdo é gerado por IA e não é recomendação de investimento. |
| RF11 | O sistema deve recusar pedidos fora do escopo educacional (garantia de lucro, manipulação de mercado, consultoria personalizada e assuntos alheios à B3). |
| RF12 | O sistema deve bloquear o envio quando detectar CPF, e-mail, telefone ou conta bancária nos campos de texto. |
| RF13 | O sistema deve exigir confirmação de revisão humana antes de gerar o parecer com dados extraídos de imagem. |
| RF14 | O sistema deve tratar erros de cada serviço de IA separadamente, com indicador de carregamento e mensagem específica, mantendo os demais resultados visíveis. |
| RF15 | O sistema deve tentar modelos alternativos quando o principal falhar e, se nenhum funcionar, explicar o motivo de cada falha. |

## Requisitos não funcionais

| ID | Requisito |
|----|-----------|
| RNF01 | **Segurança:** nenhuma chave de API pode estar no código-fonte ou no repositório. |
| RNF02 | **Privacidade:** dados pessoais não devem ser enviados aos serviços de IA. |
| RNF03 | **Desempenho:** cada tentativa de chamada à API deve ter limite de espera (45 segundos) para não travar a interface. |
| RNF04 | **Disponibilidade:** a falha de um serviço de IA não deve impedir os cálculos nem os demais serviços. |
| RNF05 | **Usabilidade:** interface em português, no estilo de painel financeiro, com cartões de métricas, selos coloridos e seções separadas por serviço. |
| RNF06 | **Responsividade:** a página deve ser utilizável em telas de computador e de celular, com modo claro e escuro automático. |
| RNF07 | **Portabilidade:** deve funcionar em navegadores modernos, sem instalação, e ser publicável em hospedagem estática (GitHub Pages). |
| RNF08 | **Manutenibilidade:** código em arquivo único, comentado, com listas de modelos configuráveis em constantes. |
| RNF09 | **Transparência:** o sistema deve informar claramente as limitações da IA e a necessidade de conferir os dados. |

## Requisitos físicos e ambientais

Não se aplica: a solução é puramente de software. Requer apenas um dispositivo com navegador moderno e conexão com a internet.

## Restrições

* Depende da Gemini API: sujeita a cotas da camada gratuita, lentidão, sobrecarga e mudança ou descontinuação de modelos.
* Sem backend, a chave de API fica no navegador do usuário; por isso é recomendado usar chaves de teste com limite de gasto.
* Os dados são fornecidos pelo usuário ou lidos de imagens, e podem conter erros; a leitura por IA não é garantida.
* O histórico usa `sessionStorage` (cerca de 5 MB) e é perdido ao fechar a aba.
* A síntese de voz pode não estar disponível em todos os planos da API.
* Uso estritamente educacional, sem caráter de recomendação.

## Critérios de sucesso

* Com os dados de exemplo (`BBAS3`, cotação 28, DY 10, P/L 5, P/VP 0,9), o sistema exibe Preço Teto de R$ 46,67 e margem de segurança de 40%.
* A partir de um print legível de indicadores, o sistema preenche os campos correspondentes e exige a revisão humana antes do parecer.
* O parecer é gerado com interpretação, justificativa dos selos, pontos fortes e riscos, sem recomendar compra ou venda.
* O áudio é gerado e tocado no player; se falhar, cálculos e parecer continuam visíveis.
* Cada tipo de entrada com dados pessoais (CPF, e-mail, telefone, conta bancária) é bloqueado, e pedidos fora do escopo são recusados.
* Quando nenhum modelo responde, a mensagem explica o motivo de cada falha.
* Um avaliador consegue testar os três serviços seguindo o README, usando apenas a própria chave.
