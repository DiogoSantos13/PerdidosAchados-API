# Perdidos e Achados — API REST

API REST da aplicação Android **Perdidos e Achados**, trabalho prático de
Desenvolvimento de Aplicações Móveis (DAM 2026/27), Licenciatura em Engenharia Informática — IPT.

**Autores:** Diogo Santos (n.º 27223) e Gabriel Vital (n.º 27217)
**App Android:** https://github.com/DiogoSantos13/PerdidosAchados

Python + Flask + SQLite (um único ficheiro de base de dados, criado no primeiro arranque com dados de exemplo).

## Correr no computador

```bash
pip install -r requirements.txt
python app.py
```

Fica em `http://localhost:5000`. **A janela tem de ficar aberta** enquanto se usa a app.
No emulador Android o computador é `http://10.0.2.2:5000/` (é este o `BASE_URL` da app).

Teste rápido no browser: http://localhost:5000/api/objetos deve mostrar a lista em JSON.

Para repor os dados iniciais: parar a API, apagar `perdidos_achados.db` e a pasta `fotos/`.

## Alojar online (Render, gratuito)

1. Em https://render.com: **New + → Blueprint** e escolher este repositório (usa o `render.yaml`).
2. No fim, o Render dá um endereço `https://perdidosachados-api.onrender.com`.
3. Na app, mudar `BASE_URL` em `retrofit/RetrofitInitializer.kt` para esse endereço (terminado em `/`).

Nota: no plano gratuito a base de dados SQLite é reposta quando o serviço reinicia,
e o primeiro pedido depois de um período parado pode demorar ~1 minuto.

## Contas iniciais

| Papel | E-mail | Palavra-passe |
|---|---|---|
| Administrador | admin@ipt.pt | admin |
| Utilizador (Diogo Santos) | aluno27223@ipt.pt | Diogo123 |
| Utilizador (Gabriel Vital) | aluno27217@ipt.pt | Gabriel123 |

As palavras-passe podem ser trocadas sem mexer no código, com as variáveis de ambiente
`PASSWORD_ADMIN`, `PASSWORD_DIOGO` e `PASSWORD_GABRIEL` (no Render: serviço → *Environment*).
As contas são criadas quando a base de dados é nova; no plano gratuito do Render isso acontece
a cada reinício. No PC, para as recriar: parar a API, apagar `perdidos_achados.db` e voltar a arrancar.

## Endpoints

| Método | Caminho | Descrição | Acesso |
|---|---|---|---|
| POST | `/api/auth/registar` | Criar conta | livre |
| POST | `/api/auth/login` | Iniciar sessão (devolve token) | livre |
| POST | `/api/auth/logout` | Terminar sessão (invalida o token) | login |
| GET | `/api/objetos?tipo=&q=&estado=` | Listar/pesquisar objetos | livre |
| GET | `/api/objetos/meus` | Objetos do utilizador | login |
| GET | `/api/objetos/{id}` | Um objeto | livre |
| POST | `/api/objetos` | Publicar objeto | login |
| PUT | `/api/objetos/{id}` | Alterar objeto | dono ou admin |
| DELETE | `/api/objetos/{id}` | Eliminar objeto | dono ou admin |
| GET | `/api/fotos/{ficheiro}` | Fotografia | livre |

Autenticação: cabeçalho `Authorization: Bearer <token>`, em que o token é um **JWT**
(JSON Web Token) assinado com HS256 pela chave `JWT_SECRET` (variável de ambiente; no Render
é gerada automaticamente pelo `render.yaml`). O JWT leva o id do utilizador (`sub`), um
identificador único (`jti`) e a data de expiração (`exp`, 30 dias).
O `jti` fica guardado na tabela `sessoes`: ao terminar sessão é apagado e o token deixa logo
de funcionar, mesmo antes de expirar. Erros devolvem sempre `{"erro": "mensagem"}`.

## Bibliotecas

- [Flask](https://flask.palletsprojects.com/) (BSD) e Werkzeug (hash das palavras-passe)
- [PyJWT](https://pyjwt.readthedocs.io/) (MIT) — criar e verificar os JWT
- [Gunicorn](https://gunicorn.org/) (MIT) — servidor para produção
