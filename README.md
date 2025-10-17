# Fluxo n8n: Revisão de Roteiro com Gemini e Slack

Este repositório contém um fluxo completo para o [n8n](https://n8n.io/) que recebe roteiros via webhook, envia o texto para revisão pela API do Google Gemini e devolve o resultado, além de notificar um canal do Slack.

## Visão geral do fluxo

1. **Webhook Trigger** – Ponto de entrada HTTP (`POST`) que recebe o texto do roteiro e informações opcionais como canal do Slack ou instruções adicionais.
2. **Validar Entrada** – Função que garante que o campo `script` foi preenchido e normaliza parâmetros como `channel`, `model` e `instructions`.
3. **Checar Erro → Resposta de Erro** – Caso o roteiro não seja enviado, retorna resposta 400 com a mensagem apropriada.
4. **Montar Prompt** – Constrói a mensagem que será enviada ao Gemini, incluindo instruções adicionais para o modelo.
5. **Chamar Gemini** – Faz a requisição `POST` à API do Gemini usando a chave definida em `GEMINI_API_KEY`.
6. **Formatar Resposta** – Extrai o texto da revisão, cria uma mensagem amigável para o Slack e mantém os dados necessários para a resposta final.
7. **Notificar Slack** – Publica a revisão no canal informado (ou canal padrão).
8. **Resposta de Sucesso** – Retorna um JSON ao solicitante contendo o texto revisado.

O arquivo JSON exportado do n8n está disponível em [`workflows/gemini_script_review.json`](workflows/gemini_script_review.json).

## Pré-requisitos

- Instância do n8n 1.0 ou superior.
- Chave de API ativa para o Google Gemini (Generative Language API).
- Aplicativo do Slack com permissões para publicar mensagens no canal desejado.

## Configuração

1. **Variáveis de ambiente**
   - `GEMINI_API_KEY`: chave da API do Gemini.
   - `SLACK_DEFAULT_CHANNEL`: canal padrão (por exemplo, `#roteiros`) usado quando a requisição não informar um canal.

2. **Credenciais no n8n**
   - Crie credenciais do tipo **Slack OAuth2** ou **Slack API** e associe ao nó “Notificar Slack”.
   - Não é necessário criar credencial dedicada para o Gemini; o nó HTTP usa diretamente a variável de ambiente.

3. **Importe o fluxo**
   - No painel do n8n, clique em **Import** → **From File** e selecione `workflows/gemini_script_review.json`.
   - Ajuste o caminho do webhook se desejar (ex.: `gemini-script-review`).

4. **Teste**
   - Publique o fluxo (toggle **Active**).
   - Envie uma requisição `POST` para o endpoint informado pelo n8n com o corpo:

     ```json
     {
       "script": "Cena 1: ...",
       "channel": "#roteiros",
       "instructions": "Priorize sugestões de ritmo."
     }
     ```

   - Verifique se o Slack recebeu a mensagem e se o webhook respondeu com `success: true`.

## Estrutura do payload

| Campo         | Tipo   | Obrigatório | Descrição |
|---------------|--------|-------------|-----------|
| `script`      | string | Sim         | Texto integral do roteiro a ser revisado. |
| `channel`     | string | Não         | Canal do Slack (`#canal` ou ID) onde o resumo será publicado. Caso ausente, o fluxo usa `SLACK_DEFAULT_CHANNEL`. |
| `instructions`| string | Não         | Instruções adicionais para orientar a revisão (por exemplo, “foque em tom humorístico”). |
| `model`       | string | Não         | Modelo Gemini a ser utilizado. Padrão: `gemini-1.5-flash-latest`. |

## Tratamento de erros

- Se `script` estiver vazio ou ausente, o fluxo retorna `HTTP 400` com `{"success": false, "error": "Forneça o texto do roteiro..."}`.
- Falhas na chamada ao Gemini ou ao Slack serão exibidas no log de execução do n8n. Considere ativar notificações de erro ou retries automáticos conforme necessário.

## Personalizações sugeridas

- Ajuste o prompt em “Montar Prompt” para refletir o tom ou critérios de avaliação específicos da sua equipe.
- Inclua nós adicionais (por exemplo, planilhas, CRM) para armazenar as revisões geradas.
- Configure um **Schedule Trigger** ou integração direta com Slack/Google Drive para automação completa do recebimento de roteiros.

---

Este fluxo oferece uma base robusta para revisão automática de roteiros com feedback rápido via Slack, permitindo que equipes criativas incorporem IA ao processo editorial.
