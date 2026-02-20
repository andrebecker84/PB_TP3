<div align="center">

![Instituto Infnet](https://img.shields.io/badge/Instituto-Infnet-blue?style=for-the-badge)
![Curso](https://img.shields.io/badge/Curso-Eng._de_Software-red?style=for-the-badge)
![Disciplina](https://img.shields.io/badge/Disciplina-Engenharia_Disciplinada_de_Software-green?style=for-the-badge)

# SAIKOO — Home Broker e Gestão de Ativos

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.3.0-6DB33F?logo=springboot&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-3.9+-blue?logo=apache-maven)
![JUnit](https://img.shields.io/badge/JUnit-5-green?logo=junit5&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-4-43B02A?logo=selenium&logoColor=white)
![Jqwik](https://img.shields.io/badge/Jqwik-1.8.5-purple)
![JaCoCo](https://img.shields.io/badge/JaCoCo-≥85%25-brightgreen)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg?logo=readme&logoColor=white)](LICENSE)

> Sistema CRUD de gestão financeira pessoal com dark theme premium, suíte de testes multi-camada (unitários, propriedades, cenários adversos e E2E Selenium) e cobertura JaCoCo ≥ 85%.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-@becker84-0077B5?logo=linkedin)](https://linkedin.com/in/becker84)
[![GitHub](https://img.shields.io/badge/GitHub-@andrebecker84-181717?logo=github&logoColor=white)](https://www.github.com/andrebecker84/)

</div>

---

## Sumário

- [Sobre o Projeto](#sobre-o-projeto)
- [Funcionalidades](#funcionalidades)
- [Demonstração Visual](#demonstração-visual)
- [Tecnologias](#tecnologias)
- [Arquitetura](#arquitetura)
- [Testes e Cobertura](#testes-e-cobertura)
- [Como Executar](#como-executar)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Decisões Técnicas](#decisões-técnicas)
- [Documentação Completa](#documentação-completa)
- [Autor](#autor)
- [Licença](#licença)

---

## Sobre o Projeto

O SAIKOO é um sistema CRUD de gestão financeira pessoal construído do zero com Java 21 e Spring Boot 3.3. Cobre o portfólio completo do investidor: Ações, FIIs, Criptomoedas, Renda Fixa, Precatórios e Ativos Reais. A interface usa dark theme premium inspirado em terminais profissionais de home broker.

O desenvolvimento priorizou três eixos: **robustez** diante de entradas inválidas e falhas inesperadas, **modularidade** que facilite testabilidade em cada camada, e uma **suíte de testes multi-camada** cobrindo desde invariantes do modelo até fluxos E2E completos no browser com Selenium.

---

## Funcionalidades

- Dashboard financeiro com widgets de patrimônio total, saldo em conta e despesas mensais; gráficos de evolução do portfólio, alocação por tipo (donut), comparativo de desempenho (Cripto Top 5 e Ações Top 5) e ranking de valor investido (Top 10)
- CRUD completo de ativos financeiros com validação de campos via Bean Validation e notificações Bootstrap Toast
- Cálculo automático de preço médio (`valorInvestido / quantidade`) encapsulado diretamente no modelo
- Tratamento centralizado de exceções via `@ControllerAdvice` sem exposição de stacktraces ao usuário (fail gracefully)
- Ticker de cotações simulado com scroll contínuo no header
- Métricas do dashboard encapsuladas em `DashboardMetrics` (Java 21 record), mantendo o controller livre de lógica de negócio

---

## Demonstração Visual

<div align="center">

![Dashboard SAIKOO](src/test/resources/screenshots/shouldVisitDashboardWithCharts_20260219-211606.png)

*Dashboard financeiro capturado durante execução do teste E2E Selenium — `shouldVisitDashboardWithCharts`*

</div>

---

## Tecnologias

| Categoria | Tecnologia           | Versão | Uso                                          |
| --------- | -------------------- | ------ | -------------------------------------------- |
| Backend   | Java                 | 21     | Linguagem principal                          |
| Backend   | Spring Boot          | 3.3.0  | Web, Data JPA, Thymeleaf, Validation         |
| Backend   | Lombok               | —      | Redução de boilerplate (Data, Builder, etc.) |
| Backend   | H2 Database          | —      | Banco em memória para dev e testes           |
| Frontend  | Thymeleaf            | SSR    | Templates com arquitetura de componentes     |
| Frontend  | Bootstrap 5 + Icons  | —      | Layout responsivo e ícones                   |
| Frontend  | Chart.js             | —      | Gráficos interativos no dashboard            |
| Testes    | JUnit 5              | —      | Estrutura e execução dos testes              |
| Testes    | Mockito              | —      | Mocks e stubs para isolamento de unidades    |
| Testes    | Selenium WebDriver   | 4      | Automação E2E no browser                     |
| Testes    | WebDriverManager     | —      | Download e configuração automática do driver |
| Testes    | Jqwik                | 1.8.5  | Property-based e fuzz testing                |
| Testes    | JaCoCo               | 0.8.12 | Cobertura de código (mínimo 85%)             |

---

## Arquitetura

A aplicação segue **Layered Architecture** com separação estrita de responsabilidades entre Controller, Service, Repository e Model. O frontend adota arquitetura de componentes com Thymeleaf Fragments.

```
src/main/java/com/infnet/financas/
├── controller/        # Roteamento HTTP — sem lógica de negócio
│   ├── AtivoController.java
│   └── HomeController.java
├── service/           # Regras de negócio + DashboardMetrics record
│   └── AtivoFinanceiroService.java
├── repository/        # Persistência JPA (Spring Data)
│   └── AtivoFinanceiroRepository.java
├── model/             # Entidade com validações e enums aninhados
│   └── AtivoFinanceiro.java
└── exception/         # Exceções de domínio e handler global
    ├── GerenciadorExcecoesGlobal.java
    ├── RecursoNaoEncontradoException.java
    └── RecursoDuplicadoException.java

src/main/resources/
├── templates/
│   ├── layout.html                        # Orquestrador de layout (~45 linhas)
│   ├── dashboard.html                     # Compõe 4 componentes do dashboard (~40 linhas)
│   ├── ativo-form.html / ativo-lista.html
│   ├── error.html / error/404.html / error/500.html
│   └── components/
│       ├── sidebar.html / topbar.html / ticker.html / toasts.html
│       └── dashboard/
│           ├── stat-widgets.html
│           ├── chart-evolution.html
│           ├── chart-comparison.html
│           └── assets-table.html
└── static/
    ├── css/saikoo.css         # Design System completo (variáveis, glassmorphism)
    └── js/dashboard-charts.js # Todos os gráficos Chart.js em IIFE
```

---

## Testes e Cobertura

### Cobertura JaCoCo

| Pacote                           | Cobertura de Linhas |
| -------------------------------- | ------------------- |
| `com.infnet.financas`            | 100%                |
| `com.infnet.financas.controller` | 100%                |
| `com.infnet.financas.service`    | 100%                |
| `com.infnet.financas.exception`  | 100%                |
| `com.infnet.financas.model`      | 86%                 |
| **Total (excl. boilerplate)**    | **≥ 85%**           |

> Exclusões do check: `SaikooApplication`, `TipoAtivo`, `CategoriaAtivo`, `AtivoFinanceiroBuilder` — código gerado pelo Lombok/Spring sem lógica testável.

### Suíte de Testes

| Arquivo                          | Tipo                    | Escopo                                                              |
| -------------------------------- | ----------------------- | ------------------------------------------------------------------- |
| `AtivoFinanceiroServiceTest`     | Unitário (Mockito)      | CRUD completo do service, dashboard metrics com e sem dados         |
| `AtivoControllerTest`            | Unitário (MockMvc)      | Rotas, binding inválido, ticker duplicado, `@ParameterizedTest`     |
| `AtivoFinanceiroRepositoryTest`  | Integração (`@DataJpaTest`) | `findByTicker`, `existsByTicker`, persistência com H2 real      |
| `AtivoFinanceiroTest`            | Unitário                | Preço médio, null/zero, constructors, equals/hashCode/toString      |
| `GerenciadorExcecoesGlobalTest`  | Unitário                | Handlers de exceção, views de erro, fail-gracefully                 |
| `HomeControllerTest`             | Unitário (MockMvc)      | Redirect raiz → dashboard                                           |
| `CenariosAdversosTest`           | Cenários adversos       | SQL injection, XSS, timeout, volume (50 req.), fail-fast            |
| `AtivoFinanceiroPropriedadeTest` | Property-Based (Jqwik)  | 4 invariantes: determinismo, positividade, BigDecimal, zero         |
| `AtivoSeleniumTest`              | E2E (Selenium)          | Cadastro, edição, exclusão, dashboard, ticker duplicado, cookie     |
| `SaikooApplicationTest`          | Contexto Spring         | Boot do contexto completo, método main                              |

```bash
# Suíte completa + relatório JaCoCo
mvn clean verify

# Relatório de cobertura
target/site/jacoco/index.html

# Screenshots Selenium
src/test/resources/screenshots/
```

---

## Como Executar

**Pré-requisitos:** Java 21+, Maven 3.9+, Google Chrome (para testes Selenium)

```bash
# Clonar o repositório
git clone https://github.com/andrebecker84/PB_TP3.git
cd PB_TP3

# Iniciar a aplicação
mvn spring-boot:run
```

| URL                                      | Descrição                    |
| ---------------------------------------- | ---------------------------- |
| `http://localhost:8080/`                 | Redireciona para o dashboard |
| `http://localhost:8080/ativos/dashboard` | Dashboard financeiro         |
| `http://localhost:8080/ativos`           | Gestão de Ativos (CRUD)      |
| `http://localhost:8080/h2-console`       | Console H2 (dev)             |

Log da aplicação: `logs/saikoo.log`

---

## Estrutura do Projeto

```
PB_TP3/
├── doc/
│   ├── DOCUMENTACAO_PB_TP3.md
│   └── images/
│       └── card.svg
├── logs/
│   └── saikoo.log
├── src/
│   ├── main/
│   │   ├── java/com/infnet/financas/
│   │   │   ├── SaikooApplication.java
│   │   │   ├── controller/
│   │   │   ├── service/
│   │   │   ├── repository/
│   │   │   ├── model/
│   │   │   └── exception/
│   │   └── resources/
│   │       ├── templates/ (layout + 4 componentes de dashboard + globais)
│   │       ├── static/css/saikoo.css
│   │       ├── static/js/dashboard-charts.js
│   │       └── application.properties
│   └── test/
│       └── java/com/infnet/financas/
│           ├── SaikooApplicationTest.java
│           ├── unit/ (8 arquivos)
│           └── selenium/
│               ├── AtivoSeleniumTest.java
│               └── pageobjects/
│                   ├── AtivoFormPage.java
│                   └── AtivoListaPage.java
├── pom.xml
├── LICENSE
└── README.md
```

---

## Decisões Técnicas

**`DashboardMetrics` como Java record** — encapsula os cálculos agregados do dashboard em estrutura imutável no service. Elimina múltiplas consultas ao banco e mantém o controller coeso (Single Responsibility).

**Arquitetura de componentes no frontend** — cada fragmento Thymeleaf em `components/` tem responsabilidade única. CSS e JS extraídos para `static/`, reduzindo `layout.html` para ~45 linhas e `dashboard.html` para ~40 linhas.

**Fail-fast via Bean Validation** — `@NotBlank`, `@NotNull`, `@PositiveOrZero`, `@PastOrPresent` nas entidades. O binding falha imediatamente no controller, sem chegar ao service.

**`GerenciadorExcecoesGlobal` com `@ControllerAdvice`** — captura qualquer exceção sem expor detalhes ao usuário. Mensagens genéricas para erros inesperados, mensagens de domínio para erros esperados.

**Jqwik com 1.000 tentativas por propriedade** — cobre combinações que testes manuais dificilmente alcançariam: overflow, precisão de BigDecimal, valores extremos. Complementa os testes unitários sem duplicar os casos já cobertos.

**H2 em memória** — elimina dependência de infraestrutura. `@DataJpaTest` sobe contexto JPA mínimo com banco real e SQL verdadeiro, garantindo ambiente limpo e reproduzível.

---

## Documentação Completa

Consulte a documentação técnica detalhada em [`doc/DOCUMENTACAO_PB_TP3.md`](doc/DOCUMENTACAO_PB_TP3.md).

---

## Autor

<div align="center">

[![Card](doc/images/card.svg)](https://github.com/andrebecker84)

</div>

---

## Licença

MIT — André Luis Becker. Consulte o arquivo [LICENSE](LICENSE).
