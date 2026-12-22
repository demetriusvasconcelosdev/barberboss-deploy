# BarberBoss pt III

Record barber revenue and export weekly totals in a containerized .NET service.

## Run locally

Use .NET 10 and `dotnet run`. POST JSON to /revenue using the fields in Entry.cs. GET the collection or append a GUID for GET, PUT or DELETE. POST login and password to /register and /login first, retaining cookies.

In-memory learning service. The shared ledger exports CSV via /revenue/report?from=2026-01-05. PDF and Excel exports are pending. Azure Pipelines builds the image. No deployment is configured.

## Project structure

Domain owns the Payment model. Application defines the record port. Infrastructure implements concurrent storage and Http maps the endpoints. Program.cs configures dependency injection.

## Verification

Run `dotnet build` and `dotnet run`.

<!-- fluxo -->
## Relatório de receitas

Faça login após o cadastro. Lance o serviço e consulte o CSV com início em 5 de janeiro. O teste executou o serviço localmente, sem publicar no Azure.

### Regras de negócio

- O login é único e a senha deve ter ao menos dez caracteres. A sessão usa cookie.
- A coleção de receitas é compartilhada pelos usuários autenticados e fica em memória.
- O lançamento exige título, forma de pagamento e valor positivo. O relatório agrega o dia inicial e os seis seguintes.

### Fluxo HTTP verificado

| Etapa | Ação | Requisição | HTTP |
| ---: | --- | --- | ---: |
| 1 | Criar conta | `POST /register` | 200 |
| 2 | Iniciar sessão | `POST /login` | 200 |
| 3 | Criar registro | `POST /revenue` | 201 |
| 4 | Listar registros | `GET /revenue` | 200 |
| 5 | Consultar por ID | `GET /revenue/{id}` | 200 |
| 6 | Atualizar dados | `PUT /revenue/{id}` | 204 |
| 7 | Exportar os sete dias em CSV | `GET /revenue/report?from=2026-01-05` | 200 |
| 8 | Remover registro | `DELETE /revenue/{id}` | 204 |
| 9 | Encerrar sessão | `POST /logout` | 200 |

### Swagger e exemplos

O [contrato OpenAPI](docs/fluxo/openapi.json) reúne as operações do exemplo e as respostas da execução local em `http://127.0.0.1:19663`. Use credenciais de teste próprias e os valores de sessão devolvidos pela sua instância. Para reproduzir a porta da captura, execute `dotnet run --urls http://127.0.0.1:19663`.

<details>
<summary>Abrir o contrato no Swagger UI local</summary>

Na raiz do repositório, execute o comando abaixo e abra [o Swagger UI](http://127.0.0.1:8091). O contêiner serve a documentação. Inicie a aplicação separadamente para consultar as rotas. As chamadas pelo navegador dependem das permissões de origem da API.

```sh
docker run --rm -p 127.0.0.1:8091:8080 \
  -v "$PWD/docs/fluxo:/exemplos:ro" \
  -e SWAGGER_JSON=/exemplos/openapi.json swaggerapi/swagger-ui
```

</details>

**1. Swagger UI com as operações de relatório de receitas**

![Swagger UI com as operações de relatório de receitas](docs/fluxo/1.png)

**2. Criar registro no Swagger UI**

![Criar registro no Swagger UI](docs/fluxo/2.png)
<!-- /fluxo -->
