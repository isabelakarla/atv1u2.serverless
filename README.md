## 📚 [Infraestrutura de Software] - [Atividade Individual 1 - Serverless]
## 👩‍💻 Aluno(a): Isabela Karla de Araújo Silva

## Sobre o Projeto
Projeto desenvolvido com **AWS SAM** para demonstrar a criação e a utilização de uma aplicação serverless na AWS. A solução utiliza API Gateway e AWS Lambda, escrita em Python 3.12, para processar pedidos de emissão de guias.

## Visão geral

Quando uma requisição `POST` chega em `/guias`, o API Gateway encaminha o corpo da mensagem para a função Lambda `HelloWorldFunction`. A função valida os dados, cria uma guia e retorna uma resposta JSON.

```text
Cliente
  |
  | POST /guias
  v
API Gateway
  |
  v
AWS Lambda - HelloWorldFunction
  |
  v
Resposta HTTP JSON
```

## Funcionalidades

- Recebe pedidos por meio do endpoint `POST /guias`.
- Valida o campo obrigatório `requisicaoId`.
- Gera o identificador da guia no formato `G-<requisicaoId>`.
- Retorna hospital e bolsas informados no pedido.
- Mantém um contador da quantidade de invocações no ambiente Lambda reutilizado.
- Permite simular uma execução demorada por meio do campo `demorar`.
- Configura o tempo máximo de execução da função como 10 segundos.

> O contador é uma variável global da função e só permanece disponível enquanto o mesmo ambiente de execução Lambda estiver ativo.

## Estrutura do projeto

```text
atv1u2.serverless/
|-- template.yaml             # Recursos AWS SAM da aplicação
|-- samconfig.toml           # Configurações locais da SAM CLI
|-- hello_world/
|   |-- app.py               # Implementação da função Lambda
|   `-- requirements.txt     # Dependências da função
|-- events/
|   |-- pedido.json          # Exemplo de evento de pedido
|   `-- event.json           # Evento padrão do SAM
|-- tests/
|   |-- unit/                # Testes unitários
|   `-- integration/         # Testes de integração
|-- evidencias/              # Evidências da atividade
`-- README.md
```

## Recursos AWS

Os recursos são definidos no arquivo [`template.yaml`](template.yaml):

| Recurso | Configuração |
|---|---|
| Runtime | Python 3.12 |
| Arquitetura | x86_64 |
| Timeout global | 10 segundos |
| Rota | `POST /guias` |
| Função | `HelloWorldFunction` |
| API | API Gateway implícita criada pelo SAM |

## Contrato da API

### Requisição

**Método:** `POST`

**Corpo:**

```json
{
  "requisicaoId": "R-001",
  "hospital": "H-Recife",
  "bolsas": ["O-NEG-0142"]
}
```

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---:|---|
| `requisicaoId` | string | Sim | Identificador usado para criar o código da guia |
| `hospital` | string | Não | Nome ou código do hospital |
| `bolsas` | array | Não | Lista de bolsas relacionadas ao pedido |
| `demorar` | boolean | Não | Quando `true`, aguarda 5 segundos antes de responder |

### Resposta de sucesso

**Status:** `201 Created`

```json
{
  "guia": "G-R-001",
  "hospital": "H-Recife",
  "bolsas": ["O-NEG-0142"],
  "invocacaoNesteAmbiente": 1
}
```

### Resposta de validação

**Status:** `400 Bad Request`

Quando o campo `requisicaoId` não é enviado:

```json
{
  "erro": "requisicaoId obrigatório"
}
```

## Pré-requisitos

Para construir e testar a aplicação localmente, instale:

- [AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-install.html)
- [Python 3](https://www.python.org/downloads/)
- [Docker](https://www.docker.com/products/docker-desktop/)

Toda a validação realizada nesta atividade foi feita localmente com AWS SAM CLI e Docker, utilizando `sam build`, `sam local invoke` e `sam local start-api`. Não foi realizado deploy na AWS até o momento.

## Build do projeto

Na raiz do repositório, execute:

```bash
sam build
```

Esse comando cria o artefato de implantação no diretório `.aws-sam/build`.

## Execução local

### Iniciar a API local

```bash
sam local start-api
```

Para iniciar a API local também com o modo de contêineres aquecidos definido como `LAZY`:

```bash
sam local start-api --warm-containers LAZY
```

A aplicação ficará disponível em `http://localhost:3000/guias`.

### Testar um pedido válido

```bash
curl.exe -X POST "http://localhost:3000/guias" `
  -H "Content-Type: application/json" `
  -d "{\"requisicaoId\":\"R-001\",\"hospital\":\"H-Recife\",\"bolsas\":[\"O-NEG-0142\"]}"
```

### Testar uma resposta inválida

```bash
curl.exe -X POST "http://localhost:3000/guias" `
  -H "Content-Type: application/json" `
  -d "{}"
```

### Invocar a função diretamente

```bash
sam local invoke HelloWorldFunction --event events/pedido.json
```

## Simulação do timeout

A função possui um timeout de 10 segundos. O campo `demorar` pode ser usado para aguardar 5 segundos em uma invocação:

```json
{
  "requisicaoId": "R-003",
  "hospital": "H-Recife",
  "bolsas": ["A-POS-0007"],
  "demorar": true
}
```

O código aguarda 5 segundos e, portanto, é concluído antes do limite configurado. Esse cenário pode ser usado para comparar o comportamento normal com o envio de uma operação que exceda o timeout.

## Implantação na AWS

Esta etapa é opcional e corresponde a uma ação futura, caso seja necessário publicar a aplicação na nuvem. Até o momento, não houve deploy na AWS nesta atividade.

Execute o primeiro deploy de forma guiada:

```bash
sam deploy --guided
```

Durante a implantação, informe ou confirme:

- **Stack Name:** nome da stack no CloudFormation.
- **AWS Region:** região da implantação.
- **Confirm changes before deploy:** revisão das alterações antes do deploy.
- **Allow SAM CLI IAM role creation:** permite a criação da função IAM necessária.
- **Save arguments to samconfig.toml:** salva as respostas para os próximos deploys.

Após o deploy, consulte o valor de saída `HelloWorldApi` no terminal ou no CloudFormation. A URL publicada será semelhante a:

```text
https://<id>.execute-api.<regiao>.amazonaws.com/Prod/guias
```

Para novos deploys, o comando pode ser:

```bash
sam deploy
```

## Testes

Instale as dependências de teste:

```bash
python -m pip install -r tests/requirements.txt
```

Execute os testes unitários:

```bash
python -m pytest tests/unit -v
```

Para executar o teste de integração, publique primeiro a stack e informe seu nome:

```bash
$env:AWS_SAM_STACK_NAME="sam-app"
python -m pytest tests/integration -v
```

> Dependendo da evolução da implementação e dos testes, ajuste os cenários unitários para validar os campos `requisicaoId`, `guia`, `hospital`, `bolsas` e os códigos HTTP 201 e 400.

## Logs

Os logs em nuvem são uma etapa opcional/futura. Depois de realizar um deploy na AWS, é possível acompanhar os logs da função implantada:

```bash
sam logs --name HelloWorldFunction --stack-name sam-app --tail
```

## Remoção da aplicação

Para remover a stack e seus recursos da AWS:

```bash
sam delete --stack-name sam-app
```

## Evidências

As capturas dos testes locais estão organizadas na pasta [`evidencias/`](evidencias/):

- [`01-sam-local-invoke-1a-invocacao-R001.jpeg`](evidencias/01-sam-local-invoke-1a-invocacao-R001.jpeg) — 1ª invocação direta com `sam local invoke`, com retorno `201` e `G-R-001`.
- [`02-sam-local-invoke-2a-invocacao-R001.jpeg`](evidencias/02-sam-local-invoke-2a-invocacao-R001.jpeg) — 2ª invocação direta com `sam local invoke`, com retorno `201` e `G-R-001`.
- [`03-post-guias-R002-H-Caruaru.jpeg`](evidencias/03-post-guias-R002-H-Caruaru.jpeg) — requisição `POST /guias` com `R-002` e `H-Caruaru`, com retorno `G-R-002`.
- [`04-post-guias-R003-demorar-Timeout10.jpeg`](evidencias/04-post-guias-R003-demorar-Timeout10.jpeg) — requisição `POST /guias` com `R-003` e `"demorar": true`, após `Timeout: 10`, com retorno `G-R-003`.
- [`05-sam-local-start-api-13-24-12.jpeg`](evidencias/05-sam-local-start-api-13-24-12.jpeg) — log do `sam local start-api` às `13:24:12`, com status `201`.

## Tecnologias utilizadas

- AWS Serverless Application Model
- AWS Lambda
- Amazon API Gateway
- Python 3.12
- AWS SAM CLI
- AWS CloudFormation
- pytest

## Análise dos experimentos

### 1. Diferença entre a 1ª e a 2ª invocação com `sam local invoke`

Nos testes locais com `sam local invoke -e events/pedido.json`, a 1ª execução registrou `Init Duration: 0.10 ms`, `Duration: 305.88 ms` e `Billed Duration: 306 ms`, enquanto a 2ª registrou `Init Duration: 0.05 ms`, `Duration: 112.52 ms` e `Billed Duration: 113 ms`. A primeira chamada demora mais porque o ambiente local monta o volume de código, inicializa o contêiner de runtime e carrega o módulo pela primeira vez, ficando mais rápida na chamada seguinte. Como o `sam local invoke` cria e encerra um contêiner isolado a cada invocação, `invocacaoNesteAmbiente` permanece em `1` em ambas.

### 2. Comportamento de `invocacaoNesteAmbiente` sem e com `--warm-containers LAZY`

Sem `--warm-containers` (`sam local start-api`), cada requisição inicia e encerra um contêiner separado, fazendo `invocacaoNesteAmbiente` retornar sempre `1`. Com `--warm-containers LAZY`, o contêiner é reaproveitado entre requisições subsequentes, mantendo o estado global em memória e incrementando `invocacaoNesteAmbiente` (`1`, `2`, `3`...) enquanto o mesmo ambiente de execução estiver ativo.

### 3. Comportamento com `"demorar": true` em `Timeout: 3` e `Timeout: 10`

Com `Timeout: 3` no `template.yaml`, a execução com `"demorar": true` (que faz `time.sleep(5)`) estoura o limite em `3000.00 ms` (`Function 'HelloWorldFunction' timed out after 3 seconds`) e resulta em erro `502` (`Internal server error`). Após alterar para `Timeout: 10` e rodar `sam build`, a mesma chamada conclui após cerca de 5 segundos e retorna `201` com a guia gerada (`G-R-003`).

### 4. Relação entre `template.yaml`, `app.py` e `events/pedido.json`

O `template.yaml` define a configuração da função Lambda (`HelloWorldFunction`), runtime (`python3.12`), memória, `Timeout`, pasta de código e rota `POST /guias` no API Gateway. O `app.py` implementa o `lambda_handler` que lê o `body` da requisição, valida `requisicaoId`, gerencia o contador em memória, aplica a espera quando `demorar` é verdadeiro e monta a resposta HTTP. Já o `events/pedido.json` fornece um payload de evento simulado para invocar a função localmente via `sam local invoke`.

### 5. Vantagens e cuidados da validação local antes do deploy

Validar localmente com AWS SAM CLI e Docker permite testar rotas, payloads, timeouts e comportamento de contêiner sem custo na nuvem e com feedback rápido. Por outro lado, a emulação local não substitui testes em ambiente AWS real, pois não reproduz fielmente latências de rede, limites de concorrência, permissões IAM nem o gerenciamento de contêineres em produção.

## Estimativa de custo mensal (AWS Lambda)

Considerando 500.000 invocações/mês, 128 MB de memória (0,125 GB) e duração média de 200 ms (0,2 s) na região `us-east-1` (sem aplicar o Free Tier):

- Requisições: (500.000 / 1.000.000) * US$ 0,20 = US$ 0,10.
- Computação: 500.000 * 0,2 s = 100.000 s -> 100.000 * 0,125 GB = 12.500 GB-s -> 12.500 * US$ 0,0000166667 ≈ US$ 0,21.
- Total estimado sem Free Tier: ~US$ 0,31/mês (dentro do Free Tier permanente da AWS Lambda — 1 milhão de requisições e 400.000 GB-s/mês — o custo mensal seria US$ 0,00).

## Declaração de uso de IA

Ferramentas de IA generativa foram utilizadas como apoio para diagnosticar ajustes de ambiente no Windows/PowerShell, revisar comandos do AWS SAM CLI e estruturar a documentação deste `README.md`. Todos os comandos, testes locais e evidências foram executados e conferidos diretamente no ambiente do projeto.
