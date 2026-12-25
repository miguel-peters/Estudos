# Estudos

Repositório com meus estudos de **APIs em Python**: como consumir uma API pública e como construir uma API REST do zero com Flask e banco de dados.

## Conteúdo

| Arquivo | O que é |
|---|---|
| `StackOverflowViewer.py` | Consome a API pública do Stack Exchange e lista as perguntas recentes do Stack Overflow que ainda não têm resposta |
| `DrinksSite.py` | API REST feita com Flask e SQLite para cadastrar, listar, buscar e remover drinks |
| `estudo.txt` | Minhas anotações sobre APIs, REST, endpoints e métodos HTTP |

## Tecnologias

- Python
- Flask
- Flask-SQLAlchemy / SQLite
- requests

## Como rodar

### 1. Clone o repositório

```bash
git clone https://github.com/miguel-peters/Estudos.git
cd Estudos
```

### 2. Crie e ative um ambiente virtual

**Windows (PowerShell):**
```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Instale as dependências

```bash
pip install -r requirements.txt
```

## StackOverflowViewer

Faz uma requisição GET para a API do Stack Exchange, percorre as perguntas mais recentes do Stack Overflow e mostra o título e o link das que ainda não foram respondidas.

```bash
python StackOverflowViewer.py
```

Exemplo de saída:
```
How to fix "ModuleNotFoundError" in Flask?
https://stackoverflow.com/questions/...
skipped
skipped
...
```

## DrinksSite (API de drinks)

```bash
python DrinksSite.py
```

A API fica disponível em `http://127.0.0.1:5000`. O banco de dados (`data.db`) é criado automaticamente na pasta `instance/` na primeira execução.

### Endpoints

| Método | Rota | O que faz |
|---|---|---|
| `GET` | `/drinks` | Lista todos os drinks |
| `GET` | `/drinks/<id>` | Busca um drink pelo id |
| `POST` | `/drinks` | Cadastra um novo drink |
| `DELETE` | `/drinks/<id>` | Remove um drink |

Para testar as rotas `POST` e `DELETE`, use uma ferramenta como o **Postman** ou o **Insomnia**.

### Exemplos

**Cadastrar um drink** (`POST /drinks`)

Corpo da requisição (JSON):
```json
{
  "name": "Caipirinha",
  "description": "Cachaça, limão, açúcar e gelo"
}
```

Resposta:
```json
{
  "id": 1
}
```

O campo `name` é obrigatório. Sem ele, a API responde com o status `400`:
```json
{
  "error": "name é obrigatório"
}
```

**Listar os drinks** (`GET /drinks`)

```json
{
  "drinks": [
    {
      "name": "Caipirinha",
      "description": "Cachaça, limão, açúcar e gelo"
    }
  ]
}
```

**Remover um drink** (`DELETE /drinks/1`)

```json
{
  "message": "Drink Removido"
}
```

Se o drink não existir, a API responde com o status `404`:
```json
{
  "error": "not found"
}
```

## Próximos passos

- [ ] Tratar o cadastro de um drink com nome repetido (hoje gera um erro interno)
- [ ] Criar uma rota `PUT` para editar um drink
- [ ] Incluir o `id` de cada drink na resposta da listagem
- [ ] Fazer um front-end simples que use a API

## Licença

Projeto de estudo, livre para consulta.

---

Feito por **Miguel Peters** · [GitHub](https://github.com/miguel-peters)
