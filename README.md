# Bot do Clima — Chatbot Telegram + N8N + OpenWeather

Chatbot no Telegram que informa a temperatura atual de qualquer cidade do Brasil. O usuário envia o nome da cidade (formato `Cidade,UF,BR`), o workflow consulta a API gratuita do OpenWeather e responde com uma mensagem curta e amigável contendo a temperatura.

Exemplo de uso:
- Usuário envia: `São Paulo,SP,BR`
- Bot responde: `🌤️ A temperatura em São Paulo é de 20°C.`
- Se a cidade não for encontrada: `❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).`

## Como o workflow funciona

1. **Telegram Trigger** — recebe a mensagem enviada pelo usuário no Telegram.
2. **Capturar Mensagem (queue)** — guarda o texto recebido na variável `queue` e o `chat_id` do usuário.
3. **Normalizar Texto** — remove espaços extras, remove acentuação e ajusta os separadores (`,`), deixando o texto no formato esperado pela API.
4. **Consultar OpenWeather** — faz a chamada HTTP para `https://api.openweathermap.org/data/2.5/weather`, enviando como Query Parameters:
   - `q`: o conteúdo da variável `queue` (cidade formatada)
   - `units`: `metric` (graus Celsius)
   - `lang`: `pt_br` (português do Brasil)
   - `appid`: a chave da API, lida da variável de ambiente `OPENWEATHER_API_KEY`
5. **Resposta Válida?** (nó IF) — verifica se o status HTTP é 200 e se o JSON retornado contém os campos esperados (`main.temp`). Caso negativo, segue para a mensagem de erro.
6. **Montar Mensagem (Fallback Determinístico)** — extrai a cidade e a temperatura (arredondada) e monta a mensagem final: `🌤️ A temperatura em {cidade} é de {temperatura}°C.`
7. **Selecionar Mensagem Final** — prepara a mensagem que será enviada ao usuário (lógica preparada para suportar melhorias futuras via IA, mas hoje usa diretamente a mensagem determinística do passo anterior).
8. **Telegram - Enviar Sucesso / Telegram - Enviar Erro** — envia a resposta final ao usuário no Telegram.

## Pré-requisitos

- Uma instância do N8N (cloud ou self-hosted/Docker).
- Uma conta no Telegram e um bot criado via [@BotFather](https://t.me/BotFather) (fora do escopo deste workflow).
- Uma chave de API gratuita do [OpenWeather](https://openweathermap.org/api).

> ⚠️ Chaves novas da OpenWeather podem levar até 2 horas para serem ativadas após a criação. Se receber erro 401 "Invalid API key" logo após gerar a chave, aguarde antes de testar de novo.

## Passos para importar o workflow no N8N

1. Acesse seu N8N (web ou local).
2. No menu lateral, vá em **Workflows** → **Add Workflow** → **Import from File** (ou use o menu "..." → "Import from File").
3. Selecione o arquivo `workflow-chatbot-telegram.json` deste repositório.
4. O workflow será importado com todos os nós, mas **sem nenhuma credencial** (elas nunca são exportadas no JSON, por segurança).

## Como inserir as credenciais no N8N

### 1. Credencial do Telegram (`TELEGRAM_BOT_TOKEN`)

1. No N8N, vá em **Credentials** → **Add Credential** → busque por **Telegram API**.
2. Cole o token do seu bot (obtido com o @BotFather no Telegram) no campo **Access Token**.
3. Salve a credencial (ex.: nome "Telegram Bot account").
4. Abra os nós **Telegram Trigger**, **Telegram - Enviar Sucesso** e **Telegram - Enviar Erro** no workflow importado e selecione essa credencial em cada um deles.

### 2. Variável de ambiente da OpenWeather (`OPENWEATHER_API_KEY`)

O workflow lê a chave da OpenWeather diretamente de uma variável de ambiente do N8N (`{{ $env.OPENWEATHER_API_KEY }}`), e não de uma credencial — assim a chave nunca fica salva dentro do JSON do workflow.

- **N8N self-hosted / Docker**: defina a variável de ambiente antes de iniciar o N8N, por exemplo no `docker-compose.yml`:
  ```yaml
  environment:
    - OPENWEATHER_API_KEY=sua_chave_aqui
  ```
- **N8N Cloud**: configure em **Settings** → **Variables**, criando uma variável chamada `OPENWEATHER_API_KEY` com o valor da sua chave.

> Nenhuma chave real está incluída neste repositório. Use sempre o `.env`/variáveis de ambiente do N8N para armazenar os valores reais. Confira o campo `appid` no nó "Consultar OpenWeather" antes de exportar o workflow — ele deve conter a expressão `{{ $env.OPENWEATHER_API_KEY }}`, nunca a chave em texto puro.

## Como executar e testar o chatbot

1. Após importar o workflow, configurar a credencial do Telegram e a variável `OPENWEATHER_API_KEY`, **ative o workflow** (toggle "Active" no canto superior direito do N8N).
2. Abra a conversa com seu bot no Telegram.
3. Envie uma mensagem com uma cidade de teste, por exemplo:
   - `Curitiba,PR,BR` → esperado: `🌤️ A temperatura em Curitiba é de XX°C.`
   - `São Paulo,SP,BR` → esperado: `🌤️ A temperatura em São Paulo é de XX°C.`
   - `Salvador,BA,BR` → esperado: `🌤️ A temperatura em Salvador é de XX°C.`
4. Envie uma cidade inexistente, por exemplo `Grifnória,BR`, e confirme que a resposta é:
   - `❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).`

## Checklist de entrega

- [x] Workflow testado com pelo menos 3 cidades reais.
- [x] Tratamento de erro testado com cidade inexistente.
- [x] Mensagens formatadas de forma amigável (emoji + texto curto).
- [x] Nenhuma credencial ou token real incluído no JSON ou neste README.
- [x] Repositório público para avaliação automática.

## Estrutura dos arquivos

```
.
├── workflow-chatbot-telegram.json   # Workflow exportado do N8N
└── README.md                        # Este arquivo
```
