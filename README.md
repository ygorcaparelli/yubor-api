# Yubor API

![Java](https://img.shields.io/badge/Java-17-blue)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.5-brightgreen)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-blue)
![Maven](https://img.shields.io/badge/Maven-Build-red)
![Status](https://img.shields.io/badge/status-academic%20project-yellow)

API REST academica desenvolvida em **Java com Spring Boot** para o estudo de caso **Yubor Solucoes**.

A proposta do projeto e representar, de forma simples e organizada, o fluxo de uma empresa que trabalha com producao sob demanda de produtos personalizados em borracha e tinta plastisol.

---

## Sumario

- [Sobre a Yubor Solucoes](#sobre-a-yubor-solucoes)
- [Objetivo do Projeto](#objetivo-do-projeto)
- [Tecnologias](#tecnologias)
- [Arquitetura](#arquitetura)
- [Entidades](#entidades)
- [Endpoints](#endpoints)
- [Configurando o PostgreSQL](#configurando-o-postgresql)
- [Como Rodar](#como-rodar)
- [Exemplos JSON](#exemplos-json)
- [Testes no Postman](#testes-no-postman)
- [Swagger](#swagger)
- [Como Subir no GitHub](#como-subir-no-github)
- [Espaco para Prints](#espaco-para-prints)

---

## Sobre a Yubor Solucoes

A **Yubor Solucoes** e uma empresa ficticia voltada para a fabricacao de produtos personalizados, como:

- chaveiros emborrachados;
- tags personalizadas;
- etiquetas resinadas;
- patches;
- logos tecnicos em borracha;
- produtos sob demanda com tinta plastisol.

O sistema foi pensado para apoiar o controle de:

- clientes;
- pedidos;
- produtos;
- estoque;
- producao;
- expedicao;
- romaneio.

---

## Objetivo do Projeto

Criar uma API REST funcional, adequada para um trabalho academico de **Paradigmas de Programacao I**, aplicando:

- arquitetura em camadas;
- persistencia com banco PostgreSQL;
- CRUD completo;
- validacao de dados;
- tratamento simples de erros;
- documentacao clara para testes.

---

## Tecnologias

| Tecnologia | Uso no Projeto |
|---|---|
| Java 17 | Linguagem principal |
| Spring Boot | Estrutura da aplicacao |
| Spring Web | Criacao dos endpoints REST |
| Spring Data JPA | Persistencia de dados |
| Hibernate | ORM |
| PostgreSQL | Banco de dados |
| Maven | Gerenciamento de dependencias |
| Bean Validation | Validacao dos campos |
| Lombok | Reducao de codigo repetitivo |
| Swagger/OpenAPI | Documentacao interativa |

---

## Arquitetura

Pacote base:

```text
br.edu.unifacef.yuborapi
```

Organizacao:

```text
yubor-api
├── src
│   └── main
│       ├── java
│       │   └── br.edu.unifacef.yuborapi
│       │       ├── controller
│       │       ├── exception
│       │       ├── model
│       │       ├── repository
│       │       ├── service
│       │       └── YuborApiApplication.java
│       └── resources
│           ├── application.properties
│           └── data.sql
├── pom.xml
├── README.md
└── .gitignore
```

### Responsabilidade das Camadas

| Camada | Responsabilidade |
|---|---|
| `model` | Entidades JPA e relacionamentos |
| `repository` | Comunicacao com o banco de dados |
| `service` | Regras de negocio e validacao de existencia |
| `controller` | Endpoints REST |
| `exception` | Tratamento de erros |

---

## Entidades

### Cliente

Representa os clientes da Yubor.

Campos principais:

- `idCliente`
- `nome`
- `cpfCnpj`
- `telefone`
- `email`
- `endereco`

Relacionamento:

- um cliente possui varios pedidos.

### Pedido

Representa um pedido feito por um cliente.

Campos principais:

- `idPedido`
- `dataPedido`
- `status`
- `valorTotal`

Relacionamentos:

- pertence a um cliente;
- possui varios itens;
- possui uma producao;
- possui uma expedicao;
- possui um romaneio.

### Produto

Representa os produtos personalizados.

Campos principais:

- `idProduto`
- `nome`
- `descricao`
- `cor`
- `tamanho`
- `tipo`
- `precoUnitario`

### ItemPedido

Resolve a relacao entre pedido e produto.

Campos principais:

- `idItemPedido`
- `quantidade`
- `valorUnitario`

### Estoque

Controla quantidade disponivel e minima por produto.

### Producao

Controla andamento produtivo de um pedido.

### Expedicao

Controla envio, transportadora e rastreio.

### Romaneio

Representa o documento de conferencia e separacao.

---

## Endpoints

| Entidade | Rota Base | GET | POST | PUT | DELETE |
|---|---|---|---|---|---|
| Cliente | `/clientes` | sim | sim | sim | sim |
| Pedido | `/pedidos` | sim | sim | sim | sim |
| ItemPedido | `/itens-pedido` | sim | sim | sim | sim |
| Produto | `/produtos` | sim | sim | sim | sim |
| Estoque | `/estoques` | sim | sim | sim | sim |
| Producao | `/producoes` | sim | sim | sim | sim |
| Expedicao | `/expedicoes` | sim | sim | sim | sim |
| Romaneio | `/romaneios` | sim | sim | sim | sim |

Formato geral:

```text
GET    /rota
GET    /rota/{id}
POST   /rota
PUT    /rota/{id}
DELETE /rota/{id}
```

---

## Configurando o PostgreSQL

No pgAdmin ou no terminal SQL, crie o banco:

```sql
CREATE DATABASE yubor_db;
```

Depois abra:

```text
src/main/resources/application.properties
```

Configuracao padrao:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/yubor_db
spring.datasource.username=postgres
spring.datasource.password=postgres
```

Se sua senha do PostgreSQL for diferente, altere:

```properties
spring.datasource.password=SUA_SENHA
```

---

## Como Rodar

### Pelo IntelliJ IDEA

1. Abra o IntelliJ.
2. Clique em **Open**.
3. Selecione a pasta `yubor-api`.
4. Aguarde o Maven baixar as dependencias.
5. Abra a classe:

```text
src/main/java/br/edu/unifacef/yuborapi/YuborApiApplication.java
```

6. Clique em **Run**.

### Pelo Terminal

Dentro da pasta `yubor-api`:

```bash
mvn spring-boot:run
```

A API ficara em:

```text
http://localhost:8080
```

---

## Swagger

Com a aplicacao rodando, acesse:

```text
http://localhost:8080/swagger-ui.html
```

O Swagger permite visualizar e testar os endpoints direto pelo navegador.

---

## Exemplos JSON

### Criar Cliente

`POST /clientes`

```json
{
  "nome": "Prime Shoes Industria",
  "cpfCnpj": "48.219.730/0001-18",
  "telefone": "(16) 99142-5080",
  "email": "compras@primeshoes.com.br",
  "endereco": "Avenida Brasil, 1580 - Franca/SP"
}
```

### Criar Produto

`POST /produtos`

```json
{
  "nome": "Chaveiro emborrachado 3D",
  "descricao": "Produto personalizado em borracha e tinta plastisol",
  "cor": "Azul e amarelo",
  "tamanho": "Medio",
  "tipo": "Chaveiro",
  "precoUnitario": 5.90
}
```

### Criar Pedido

`POST /pedidos`

```json
{
  "dataPedido": "2026-06-28",
  "status": "NOVO",
  "valorTotal": 590.00,
  "cliente": {
    "idCliente": 1
  }
}
```

### Criar Item do Pedido

`POST /itens-pedido`

```json
{
  "quantidade": 100,
  "valorUnitario": 5.90,
  "pedido": {
    "idPedido": 1
  },
  "produto": {
    "idProduto": 1
  }
}
```

### Criar Estoque

`POST /estoques`

```json
{
  "quantidadeDisponivel": 500,
  "quantidadeMinima": 100,
  "produto": {
    "idProduto": 1
  }
}
```

---

## Testes no Postman

Sequencia sugerida:

1. `POST /clientes`
2. `GET /clientes`
3. `POST /produtos`
4. `GET /produtos`
5. `POST /pedidos`
6. `POST /itens-pedido`
7. `GET /pedidos`

URLs:

```text
http://localhost:8080/clientes
http://localhost:8080/produtos
http://localhost:8080/pedidos
http://localhost:8080/itens-pedido
http://localhost:8080/estoques
http://localhost:8080/producoes
http://localhost:8080/expedicoes
http://localhost:8080/romaneios
```

---

## Tratamento de Erros

Quando um registro nao existe:

```json
{
  "erro": "Registro nao encontrado",
  "mensagem": "Cliente nao encontrado: 99",
  "status": 404
}
```

Quando dados obrigatorios sao invalidos:

```json
{
  "erro": "Dados invalidos",
  "status": 400,
  "campos": {
    "nome": "O nome do cliente e obrigatorio"
  }
}
```

---

## Espaco para Prints

Use esta parte no trabalho para inserir evidencias dos testes:

```text
Print 1 - Banco criado no pgAdmin:

Print 2 - Aplicacao rodando no IntelliJ:

Print 3 - POST /clientes no Postman:

Print 4 - GET /clientes no Postman:

Print 5 - Swagger aberto no navegador:
```

---

## Como Subir no GitHub

Crie um repositorio no GitHub com o nome sugerido:

```text
yubor-api
```

Depois, dentro da pasta do projeto:

```bash
git init
git add .
git commit -m "Projeto API REST Yubor Solucoes"
git branch -M main
git remote add origin LINK_DO_REPOSITORIO
git push -u origin main
```

Exemplo:

```bash
git remote add origin https://github.com/seu-usuario/yubor-api.git
```

---

## Autor

Projeto academico desenvolvido para estudo de API REST com Java, Spring Boot e PostgreSQL.

```text
Aluno: Ygor
Curso/Disciplina: Paradigmas de Programacao I
Tema: API REST com arquitetura em camadas
```
