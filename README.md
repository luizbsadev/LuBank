# 🏦 Banco Digital API

API de um banco digital construída com **Java 21** e **Spring Boot 4**, focada em problemas reais do domínio financeiro: consistência transacional, concorrência, idempotência e auditoria.

---

## 📌 Sobre o projeto

O objetivo é construir, de forma incremental, um sistema bancário próximo da realidade. A **Fase 1** é um **monólito modular** com as operações essenciais de uma conta bancária. Nas fases seguintes, serviços serão extraídos onde houver ganho real (notificações, antifraude), usando mensageria.

## ✅ Funcionalidades (MVP)

| Funcionalidade | Critério de pronto |
|---|---|
| **Cadastro** | Cria usuário com senha criptografada (BCrypt) e abre conta com saldo zero. E-mail e CPF não se repetem. |
| **Login** | Retorna um JWT válido; credenciais inválidas retornam `401`. |
| **Depósito** | Aceita apenas valor positivo; cria o lançamento e atualiza o saldo na mesma transação. |
| **Saque** | Falha por completo se faltar saldo; o saldo nunca fica negativo, mesmo com requisições simultâneas. |
| **Saldo** | Mostra o saldo atual da conta do usuário autenticado. |
| **Extrato** | Lista os lançamentos em ordem cronológica, com paginação. |
| **Transferência** | Debita a origem e credita o destino atomicamente; reenviar a mesma requisição não transfere duas vezes (idempotência). |

**Fora do escopo por enquanto:** cartões, empréstimos, Pix, boleto, investimentos e front-end elaborado.

## 🧱 Stack

- **Linguagem/Framework:** Java 21, Spring Boot 4 (Web, Data JPA, Security, Validation)
- **Banco de dados:** PostgreSQL + Flyway (migrations versionadas)
- **Autenticação:** JWT
- **Testes:** JUnit 5, Mockito, Testcontainers
- **Infraestrutura:** Docker e docker-compose
- **Documentação da API:** Swagger / OpenAPI
- **CI:** GitHub Actions

## 🗂️ Arquitetura

Monólito modular: uma única aplicação, com módulos isolados que não acessam o interior uns dos outros.

```

src/main/java/com/seuusuario/banco
├── usuario/        # cadastro, autenticação
├── conta/          # conta e saldo
└── transacao/      # depósito, saque, transferência, extrato
```

### Modelo de domínio

- **Usuario:** id, nome, email, cpf, senhaHash
- **Conta:** id, usuario, saldo, versao (controle de concorrência)
- **Lancamento:** id, conta, tipo (`DEPOSITO`, `SAQUE`, `TRANSFERENCIA_ENVIADA`, `TRANSFERENCIA_RECEBIDA`), valor, saldoApos, criadoEm, idTransferencia

### Decisões importantes

- Valores monetários usam `BigDecimal`, nunca `double`.
- Todo movimento gera um **lançamento** imutável; o saldo é sempre coerente com eles.
- Concorrência tratada com controle otimista (`@Version`) ou lock pessimista.
- Transferências usam `@Transactional` e uma **chave de idempotência**.

As decisões completas ficam registradas em [`docs/adr`](docs/adr).

## 🚀 Como rodar

### Pré-requisitos

- Java 21
- Docker e Docker Compose
- Maven (ou use o wrapper `./mvnw`)


## 🧪 Testes

```bash
./mvnw test
```

Os testes de integração usam **Testcontainers** (é preciso ter o Docker rodando) e cobrem, entre outros, saldo insuficiente, saques concorrentes e idempotência de transferências.

## 🗺️ Roadmap

- [x] Definição do escopo do MVP
- [ ] **Fase 1:** monólito (cadastro, login, depósito, saque, saldo, extrato, transferência)
- [ ] **Fase 2:** mensageria (RabbitMQ/Kafka) com padrão Outbox
- [ ] **Fase 3:** extração de serviços de notificações e antifraude
- [ ] **Fase 4:** observabilidade (logs estruturados, Prometheus, Grafana, tracing)

## 🤝 Contribuindo

Sugestões e issues são bem-vindas. Para mudanças maiores, abra uma issue antes para discutirmos a ideia.


