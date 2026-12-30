# API de tarefas com Flask

API simples de lista de tarefas, com criar, listar, atualizar e apagar.

## Rotas

| Método | Rota | O que faz |
|---|---|---|
| POST | `/tasks` | Cria uma tarefa |
| GET | `/tasks` | Lista as tarefas e o total |
| GET | `/tasks/<id>` | Mostra uma tarefa |
| PUT | `/tasks/<id>` | Atualiza uma tarefa |
| DELETE | `/tasks/<id>` | Apaga uma tarefa |

Campos: `title`, `description` e `completed`.

A documentação está em `openapi.yaml`, e a coleção do Postman também está no repositório.

## Tecnologias

Python, Flask e OpenAPI.

## Como rodar

```bash
git clone https://github.com/mvitoriaaa/api_flask.git
cd api_flask
python -m venv .venv
source .venv/bin/activate   # no Windows: .venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

A API fica em `http://localhost:5000`.

As tarefas ficam na memória, então somem quando a API é desligada.

---

Mais projetos no meu [portfólio](https://portifolio-arkill.vercel.app).
