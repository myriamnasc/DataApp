# 🛒 DataApp -- Lista do Mercado Inteligente

Aplicação desenvolvida em Python e Streamlit para organizar compras e
gerar sugestões inteligentes de reposição de produtos com base no
histórico de consumo.

O sistema utiliza SQL para analisar a frequência de compras, calcular o
intervalo médio entre aquisições e identificar quais produtos podem
precisar ser comprados novamente. Também conta com integração com
inteligência artificial para leitura de notas fiscais e extração
automática de informações dos produtos.

## 🎯 Objetivo do projeto

O DataApp transforma o histórico de compras em informações úteis para o
planejamento das próximas idas ao mercado.

A partir dos registros anteriores, a aplicação identifica os padrões de
compra de cada produto e apresenta sugestões considerando o tempo médio
entre as aquisições e os dias que o usuário pretende ficar sem ir ao
mercado.

## ✨ Funcionalidades

-   **Lista inteligente:** identifica produtos que podem precisar de
    reposição com base na frequência histórica de compras.
-   **Cadastro de compras:** permite registrar produtos, datas e
    valores.
-   **Importação de histórico:** possibilita importar registros
    anteriores por meio de arquivos CSV.
-   **Leitura de notas fiscais com IA:** utiliza o Google Gemini para
    extrair informações de notas fiscais a partir de imagens.
-   **Revisão dos dados:** permite visualizar e editar os dados
    extraídos pela IA ou importados antes de registrá-los.
-   **Autenticação com Google:** utiliza o sistema de autenticação do
    Streamlit e restringe o acesso ao e-mail autorizado.

## 🧠 Como funciona a lista inteligente?

A aplicação utiliza o histórico de compras para calcular o intervalo
médio de dias entre as aquisições de cada produto.

A consulta SQL utiliza funções como `LAG()`, `AVG()` e `JULIANDAY()`
para identificar a data da compra anterior, calcular a frequência média
e descobrir quantos dias se passaram desde a última aquisição.

Em seguida, o Python compara essas informações com a quantidade de dias
que o usuário pretende ficar sem voltar ao mercado.

A regra utilizada é:

``` python
dias_ult_compra + numero_dias_adiante > avg_diff_dias
```

Quando a condição é verdadeira, o produto recebe a indicação de compra.

**Exemplo:**

-   Dias desde a última compra: 12
-   Dias previstos até a próxima ida ao mercado: 5
-   Intervalo médio entre compras: 15 dias

Resultado:

``` python
12 + 5 > 15
```

Como a condição é verdadeira, o produto é indicado para compra.

A recomendação é baseada em regras matemáticas e análise do histórico,
não em um modelo de machine learning.

## 🤖 Integração com inteligência artificial

A funcionalidade de leitura de notas fiscais utiliza a API do Google
Gemini, por meio da biblioteca `google-genai`.

O usuário envia uma imagem da nota fiscal e o modelo Gemini recebe a
imagem acompanhada de um prompt com instruções para extrair:

-   Nome do produto;
-   Valor do produto;
-   Data da compra.

O prompt também recebe a lista de produtos já cadastrados, utilizada
como referência para padronizar os nomes.

A resposta é estruturada em JSON e convertida em um DataFrame com
Pandas. Antes de salvar os registros no banco de dados, o usuário pode
revisar as informações extraídas.

## 🛠️ Tecnologias utilizadas

  Tecnologia          Aplicação no projeto
  ------------------- ------------------------------------------------------------
  Python              Linguagem principal da aplicação.
  Streamlit           Desenvolvimento da interface e autenticação.
  Pandas              Manipulação e organização dos dados.
  SQL                 Consultas, agrupamentos e análise do histórico de compras.
  SQLite              Armazenamento dos registros de compras.
  SQLAlchemy          Conexão com o banco de dados.
  Google Gemini       Extração de informações de notas fiscais.
  Google Gen AI SDK   Integração entre Python e Gemini.
  Python-dotenv       Gerenciamento das variáveis de ambiente.

## 📁 Estrutura do projeto

``` text
DataApp/
│
├── main.py
├── gen_ai.py
├── query_inteligente.sql
├── prompt_template.md
├── resposta_template.json
├── requirements.txt
├── .env.example
├── .gitignore
│
├── .streamlit/
│   └── secrets.toml
│
└── database.db
```

**Descrição dos principais arquivos:**

-   `main.py`: aplicação principal, interface, cadastro de compras,
    importação de arquivos e autenticação.
-   `gen_ai.py`: conexão com a API do Google Gemini e processamento das
    imagens.
-   `query_inteligente.sql`: consulta responsável pelos cálculos
    estatísticos do histórico de compras.
-   `prompt_template.md`: instruções enviadas ao Gemini para extração
    dos dados das notas fiscais.
-   `resposta_template.json`: estrutura esperada para os dados
    retornados pela IA.
-   `requirements.txt`: dependências necessárias para executar o
    projeto.
-   `.env`: variáveis de ambiente, criado localmente.
-   `.streamlit/secrets.toml`: configurações de autenticação do Google.

O banco `database.db` é criado localmente quando os primeiros registros
são inseridos.

## ⚙️ Instalação e configuração

### 1. Pré-requisitos

Antes de começar, você precisa ter instalado:

-   [Python](https://www.python.org/downloads/) (versão 3.10 ou
    superior).
-   [Git](https://git-scm.com/downloads/).
-   Uma conta Google.
-   Uma chave de API do [Google AI
    Studio](https://aistudio.google.com/apikey).

### 2. Clonar o repositório

Abra o terminal e execute:

``` bash
git clone URL_DO_REPOSITORIO
```

Entre na pasta do projeto:

``` bash
cd DataApp
```

### 3. Criar ambiente virtual

Recomenda-se utilizar um ambiente virtual para isolar as dependências do
projeto.

**Windows (PowerShell):**

``` powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

``` bash
python3 -m venv .venv
source .venv/bin/activate
```

### 4. Instalar as dependências

Com o ambiente virtual ativado, execute:

``` bash
pip install -r requirements.txt
```

### 5. Configurar as variáveis de ambiente

Crie um arquivo chamado `.env` na raiz do projeto.

Utilize o `.env.example` como referência:

``` env
GEMINI_API_KEY=sua_chave_api_gemini
EMAIL_AUTHORIZED=seu_email@gmail.com
```

-   `GEMINI_API_KEY`: chave de acesso à API do Google Gemini.
-   `EMAIL_AUTHORIZED`: endereço de e-mail autorizado a acessar a
    aplicação.

A chave da API pode ser obtida no [Google AI
Studio](https://aistudio.google.com/apikey).

**Importante:** não compartilhe o arquivo `.env` nem envie suas
credenciais para o GitHub.

### 6. Configurar autenticação com Google

A aplicação utiliza a autenticação nativa do Streamlit por meio de
`st.login()`, `st.user` e `st.logout()`.

Para habilitar o login, é necessário configurar um cliente OAuth 2.0 no
[Google Cloud Console](https://console.cloud.google.com/).

Crie um cliente OAuth do tipo aplicativo da Web e configure o endereço
de redirecionamento:

``` text
http://localhost:8501/oauth2callback
```

Na raiz do projeto, crie a pasta `.streamlit` e, dentro dela, o arquivo
`secrets.toml`.

Configure o arquivo com as credenciais obtidas no Google Cloud:

``` toml
[auth]
redirect_uri = "http://localhost:8501/oauth2callback"
cookie_secret = "gere_uma_chave_secreta_forte"
client_id = "SEU_CLIENT_ID"
client_secret = "SEU_CLIENT_SECRET"
server_metadata_url = "https://accounts.google.com/.well-known/openid-configuration"
```

O `cookie_secret` deve ser uma sequência aleatória forte. O endereço de
redirecionamento e a configuração do cliente devem corresponder aos
cadastrados no Google Cloud.

O acesso à aplicação também depende da variável `EMAIL_AUTHORIZED`
configurada no `.env`. Somente o e-mail correspondente poderá utilizar
as funcionalidades do sistema.


## ▶️ Executando a aplicação

Depois de instalar as dependências e concluir as configurações, execute:

``` bash
streamlit run main.py
```

A aplicação será disponibilizada localmente, normalmente no endereço:

``` text
http://localhost:8501
```

## 📊 Importação do histórico de compras

A aplicação permite importar um histórico de compras por meio de
arquivos CSV.

O arquivo deve possuir as seguintes colunas:

  Coluna            Descrição          Exemplo
  ----------------- ------------------ ------------
  `dt_compra`       Data da compra     2026-01-05
  `produto`         Nome do produto    Arroz
  `valor_produto`   Valor do produto   24.90

Exemplo de conteúdo:

``` csv
dt_compra,produto,valor_produto
2026-01-05,Arroz,24.90
2026-01-05,Feijão,8.90
2026-01-20,Arroz,25.50
2026-01-20,Feijão,9.20
```

Após selecionar o arquivo, os dados poderão ser revisados e registrados
no banco de dados.

**Observação:** para que a lista inteligente consiga calcular a
frequência de compras, é necessário possuir registros em datas
diferentes para cada produto.

## 🔒 Segurança

-   Não disponibilize chaves de API, senhas ou credenciais OAuth no
    repositório.
-   Mantenha os arquivos `.env` e `.streamlit/secrets.toml` no
    `.gitignore`.
-   Não compartilhe bancos de dados que contenham informações pessoais
    ou registros privados.
-   Configure suas próprias credenciais antes de executar a aplicação.

## 🚀 Possíveis melhorias futuras

-   Implementar uma seleção interativa dos produtos recomendados.
-   Adicionar gráficos para visualizar a evolução dos gastos.
-   Criar relatórios mensais de consumo.
-   Permitir o gerenciamento de diferentes usuários e históricos de
    compras.
-   Aprimorar as recomendações considerando sazonalidade e variações no
    consumo.

