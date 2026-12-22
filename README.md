# DioBank — Linguagem natural para SQL

Projeto educacional da DIO que explora a integração de modelos de linguagem com um banco MySQL para converter perguntas em consultas SQL.

## Tecnologias

Python, Streamlit, MySQL, OpenAI API, pandas e python-dotenv.

## Estrutura

- agentes/terminal_agent.py: agente de terminal.
- agentes/streamlit_agent.py: interface Streamlit.
- protocolos/prompt.json: instruções do agente.
- requirements.txt: dependências.
- .env.example: modelo de configuração local.

## Configuração

Crie um ambiente virtual, instale as dependências e copie .env.example para .env. Preencha os parâmetros localmente, sem publicar credenciais.

~~~bash
python -m venv .venv
pip install -r requirements.txt
~~~

Com o ambiente ativado, execute:

~~~bash
python agentes/terminal_agent.py
~~~

Ou utilize a interface web:

~~~bash
streamlit run agentes/streamlit_agent.py
~~~

## Segurança

Utilize exclusivamente um banco de demonstração, com dados fictícios e um usuário de leitura restrita. Consultas geradas por modelos de linguagem precisam de validação antes da execução. Não utilize este protótipo diretamente em bancos de produção.
