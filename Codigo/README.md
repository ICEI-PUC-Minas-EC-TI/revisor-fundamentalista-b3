# Código do Projeto

Aplicação web do **Revisor B3**, feita em HTML, CSS e JavaScript puro. Não há etapa de compilação nem dependências para instalar.

## Arquivos

* `index.html` — Arquivo único da aplicação, com a estrutura da página (chave da API, dados da ação, indicadores, parecer, áudio e histórico), o estilo (CSS) e a lógica (JavaScript): chamadas à API, cálculos, selos, controles éticos, tratamento de erros e histórico da sessão.

## Serviços de IA utilizados

Todos usam a Gemini API (Google AI Studio). Cada serviço tem uma lista de modelos em ordem de preferência: se o primeiro falhar (lentidão, cota ou sobrecarga), o app tenta o próximo.

| Serviço | Modelos | Endpoint |
|---------|---------|----------|
| Visão (leitura de imagem) | `gemini-3.5-flash-lite`, `gemini-3.8-flash`, `gemini-2.5-flash` | `/v1beta/models/{modelo}:generateContent` |
| Texto (parecer) | `gemini-3.5-flash-lite`, `gemini-3.8-flash`, `gemini-2.5-flash` | `/v1beta/models/{modelo}:generateContent` |
| Voz (resumo em áudio) | `gemini-3.8-flash-lite-tts`, `gemini-3.8-flash-tts`, `gemini-2.5-flash-preview-tts` | `/v1beta/models/{modelo}:generateContent` |

Endereço base: `https://generativelanguage.googleapis.com`. As listas de modelos ficam nas constantes `TEXT_MODELS` e `TTS_MODELS` do `index.html`.

## Como executar

1. Abra o arquivo `index.html` no navegador (duplo clique) ou use a versão publicada.
2. Se aparecer "Falha de rede" ao abrir o arquivo localmente, abra esta pasta com um servidor local (por exemplo, a extensão Live Server do VS Code, ou `python -m http.server 8000`) e acesse `http://localhost:8000`.
3. Gere uma chave em https://aistudio.google.com/apikey e cole no campo do topo da página.
4. Clique em **Salvar na sessão** e depois em **Testar conexão**.

Versão publicada: https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/

## Chave da API

A chave não é versionada nem fica no código: o usuário a digita na página, e ela fica apenas em `sessionStorage` (é apagada ao fechar a aba ou em **Limpar chave**). Se guardar a chave em um arquivo local (`chaves-teste.txt`), ele já está no `.gitignore`.

## Limites

* **Tentativas:** cada chamada espera até 45 segundos por modelo, com até 2 rodadas pela lista. Se nenhum responder, o app explica o motivo de cada falha.
* **Imagem:** formatos de imagem aceitos pelo navegador e pela API (PNG, JPEG e WebP funcionam bem). O app não impõe limite de tamanho; vale o limite da API para envio direto.
* **Texto:** o campo de observações não tem limite fixo e passa por filtro de dados pessoais e de escopo.
* **Ticker:** formato da B3, quatro letras e um ou dois números (por exemplo, `BBAS3`, `ITUB4`).
* **Histórico:** fica em `sessionStorage` (cerca de 5 MB). Se o áudio não couber, o histórico guarda só os indicadores e o parecer.
* **Cota:** a camada gratuita da Gemini API tem limites por minuto e por dia, e os modelos podem ficar sobrecarregados.
