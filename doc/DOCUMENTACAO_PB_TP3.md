# SAIKOO — Documentação Técnica

**Projeto:** PB_TP3 — Teste de Performance 3
**Disciplina:** Engenharia Disciplinada de Software
**Aluno:** André Luis Becker
**Tecnologia:** Java 21 · Spring Boot 3.3 · Maven

---

## Sumário

- [1. Visão Geral](#1-visão-geral)
- [2. Arquitetura e Camadas](#2-arquitetura-e-camadas)
- [3. Arquitetura de Componentes — Frontend](#3-arquitetura-de-componentes--frontend)
- [4. Estratégia de Testes](#4-estratégia-de-testes)
- [5. Cenários Adversos e Técnicas de Robustez](#5-cenários-adversos-e-técnicas-de-robustez)
- [6. Cobertura JaCoCo](#6-cobertura-jacoco)
- [7. Justificativas Técnicas](#7-justificativas-técnicas)
- [8. Como Executar](#8-como-executar)
- [9. Referências](#9-referências)

---

## 1. Visão Geral

O SAIKOO é um sistema de gestão financeira pessoal construído do zero com Java 21 e Spring Boot 3.3. Cobre o ciclo completo de um portfólio de investimentos: Ações (nacionais e internacionais), FIIs, Criptomoedas, Renda Fixa, Precatórios e Ativos Reais (imóveis, ouro, terrenos agrícolas, equipamentos pesados).

O projeto foi estruturado em torno de três diretrizes: **robustez** diante de entradas inválidas e falhas inesperadas; **modularidade** que permita testar cada camada de forma isolada; e uma **interface profissional** com dark theme inspirado em terminais de home broker.

### Funcionalidades implementadas

- **Dashboard** com widgets de patrimônio total, saldo em conta e despesas mensais; gráficos de evolução do portfólio, alocação por tipo (donut), comparativo de desempenho separado entre Criptomoedas (Top 5) e Ações (Top 5), e ranking de valor investido (Top 10)
- **Portfólio** com CRUD completo: cadastro, listagem em tabela, edição e exclusão com confirmação via dialog
- **Cálculo automático de preço médio** (`valorInvestido / quantidade`) encapsulado no modelo — sem lógica de negócio no controller
- **Métricas do dashboard** encapsuladas em `DashboardMetrics` (Java 21 record) no service, mantendo o controller coeso
- **Notificações Bootstrap Toast** para sucesso e erro em todas as operações CRUD
- **Ticker** de cotações simulado com scroll contínuo no header
- **Tratamento centralizado de exceções** via `@ControllerAdvice` sem exposição de stacktraces ao usuário

---

## 2. Arquitetura e Camadas

A aplicação segue **Layered Architecture** com separação estrita de responsabilidades entre as camadas MVC.

```
src/
├── main/
│   ├── java/com/infnet/financas/
│   │   ├── SaikooApplication.java
│   │   ├── controller/
│   │   │   ├── AtivoController.java          # Roteamento HTTP — zero lógica de negócio
│   │   │   └── HomeController.java           # Redirect / → /ativos/dashboard
│   │   ├── service/
│   │   │   └── AtivoFinanceiroService.java   # Regras de negócio + DashboardMetrics record
│   │   ├── repository/
│   │   │   └── AtivoFinanceiroRepository.java
│   │   ├── model/
│   │   │   └── AtivoFinanceiro.java          # Entidade JPA + enums aninhados + getPrecoMedio()
│   │   └── exception/
│   │       ├── GerenciadorExcecoesGlobal.java
│   │       ├── RecursoNaoEncontradoException.java
│   │       └── RecursoDuplicadoException.java
│   └── resources/
│       ├── templates/
│       │   ├── layout.html                   # Orquestrador de layout (~45 linhas)
│       │   ├── dashboard.html                # Compõe 4 componentes do dashboard (~40 linhas)
│       │   ├── ativo-lista.html
│       │   ├── ativo-form.html
│       │   ├── error.html
│       │   ├── error/404.html
│       │   ├── error/500.html
│       │   └── components/
│       │       ├── sidebar.html
│       │       ├── topbar.html
│       │       ├── ticker.html
│       │       ├── toasts.html
│       │       └── dashboard/
│       │           ├── stat-widgets.html
│       │           ├── chart-evolution.html
│       │           ├── chart-comparison.html
│       │           └── assets-table.html
│       ├── static/
│       │   ├── css/saikoo.css               # Design System completo
│       │   └── js/dashboard-charts.js       # Todos os gráficos Chart.js (IIFE)
│       └── application.properties
└── test/
    └── java/com/infnet/financas/
        ├── SaikooApplicationTest.java
        ├── unit/
        │   ├── AtivoControllerTest.java
        │   ├── AtivoFinanceiroServiceTest.java
        │   ├── AtivoFinanceiroRepositoryTest.java
        │   ├── AtivoFinanceiroTest.java
        │   ├── AtivoFinanceiroPropriedadeTest.java
        │   ├── GerenciadorExcecoesGlobalTest.java
        │   ├── HomeControllerTest.java
        │   └── CenariosAdversosTest.java
        └── selenium/
            ├── AtivoSeleniumTest.java
            └── pageobjects/
                ├── AtivoFormPage.java
                └── AtivoListaPage.java
```

### Controller — `HomeController`

Responsabilidade única: redireciona o contexto raiz (`/`) para `/ativos/dashboard`. Elimina o 404 ao acessar `http://localhost:8080/` sem adicionar lógica ao controller principal.

### Controller — `AtivoController`

Mapeia todos os endpoints sob `/ativos`. Delega **toda** lógica ao service — inclusive os cálculos do dashboard, que chegam prontos como `DashboardMetrics` record. O método privado `popularModelFormulario()` elimina a triplicação do carregamento de enums (DRY). Em erros de binding ou duplicidade, retorna ao formulário com mensagens descritivas sem expor detalhes internos.

### Service — `AtivoFinanceiroService`

Contém toda a regra de negócio. O método `buildDashboardMetrics()` encapsula os cálculos agregados (`totalInvestido`, `alocacaoPorTipo`, `tipoMaiorAlocacao`, `patrimonioTotal`) em um record Java 21 imutável, evitando múltiplas consultas ao banco e mantendo o controller coeso. Lança `RecursoNaoEncontradoException` e `RecursoDuplicadoException` — exceções de domínio que expressam a intenção do erro.

### Model — `AtivoFinanceiro`

Entidade JPA com `@Table(name = "ativo_financeiro")` explícito e validações declarativas via Bean Validation:

| Campo                | Tipo                  | Validação                             |
| -------------------- | --------------------- | ------------------------------------- |
| `ticker`             | String                | `@NotBlank`, `@Column(unique = true)` |
| `nome`               | String                | `@NotBlank`                           |
| `tipo`               | TipoAtivo (enum)      | `@NotNull`                            |
| `categoria`          | CategoriaAtivo (enum) | `@NotNull`                            |
| `valorInvestido`     | BigDecimal            | `@NotNull`, `@PositiveOrZero`         |
| `quantidade`         | Double                | `@NotNull`, `@Positive`               |
| `dataUltimaOperacao` | LocalDate             | `@NotNull`, `@PastOrPresent`          |

O método `getPrecoMedio()` retorna `BigDecimal.ZERO` para `quantidade <= 0` ou `null` — defensivo e sem lançar exceção para estados provisórios durante o binding do formulário.

**Enums aninhados:**
- `TipoAtivo`: ACAO, FII, CRIPTOMOEDA, RENDA_FIXA, ETF, IMOVEL, PRECATORIO, OURO, TERRENO_AGRO, EQUIPAMENTO_PESADO
- `CategoriaAtivo`: RENDA_VARIAVEL, RENDA_FIXA, ATIVO_REAL, CRIPTODIVISA

### Exception Handling — `GerenciadorExcecoesGlobal`

Centraliza o tratamento via `@ControllerAdvice`. Handlers específicos para `RecursoNaoEncontradoException` e `RecursoDuplicadoException` retornam mensagens de domínio na view `error`. O handler genérico para `Exception.class` captura qualquer erro inesperado e retorna mensagem genérica e segura — sem expor stacktraces, detalhes de banco ou informações de infraestrutura ao usuário (fail gracefully). Um handler separado para `NoResourceFoundException` suprime os logs de erro de recursos estáticos não encontrados.

---

## 3. Arquitetura de Componentes — Frontend

A interface web adota arquitetura de componentes com **Thymeleaf Fragments** organizados sob `templates/components/`.

### Componentes Globais

| Componente | Arquivo                    | Responsabilidade                         |
| ---------- | -------------------------- | ---------------------------------------- |
| Sidebar    | `components/sidebar.html`  | Navegação lateral, logo e menu           |
| Topbar     | `components/topbar.html`   | Header fixo com título e ações           |
| Ticker     | `components/ticker.html`   | Faixa de cotações simuladas com scroll   |
| Toasts     | `components/toasts.html`   | Notificações de sucesso e erro           |

### Componentes do Dashboard

| Componente       | Arquivo                                      | Responsabilidade                          |
| ---------------- | -------------------------------------------- | ----------------------------------------- |
| Stat Widgets     | `components/dashboard/stat-widgets.html`     | 3 cards de sumário (patrimônio, saldo, despesas) |
| Chart Evolution  | `components/dashboard/chart-evolution.html`  | Evolução do portfólio + donut de alocação |
| Chart Comparison | `components/dashboard/chart-comparison.html` | Comparativo cripto + ações + barra Top 10 |
| Assets Table     | `components/dashboard/assets-table.html`     | Tabela de ativos com estado vazio         |

O `layout.html` é um orquestrador puro com ~45 linhas. O `dashboard.html` compõe seus 4 componentes em ~40 linhas. Nenhum template contém CSS ou JavaScript inline.

### Separação CSS e JS

| Arquivo                         | Conteúdo                                                                        |
| ------------------------------- | ------------------------------------------------------------------------------- |
| `static/css/saikoo.css`         | Design System: variáveis CSS, glassmorphism, componentes (badge, ticker, table) |
| `static/js/dashboard-charts.js` | IIFE com todos os gráficos Chart.js — sparklines, line, donut, bar, comparativo |

---

## 4. Estratégia de Testes

A suíte cobre três camadas da pirâmide de testes: unitária, integração/propriedades e E2E. Cobertura medida pelo JaCoCo acima de 85% sobre as classes com lógica real.

### 4.1. Testes Unitários com Mockito

**`AtivoFinanceiroServiceTest`** — service isolado com repository mockado (12 testes):

- Busca por ID com sucesso e com ID inexistente → `RecursoNaoEncontradoException`
- Salvamento bem-sucedido e com ticker duplicado → `RecursoDuplicadoException`
- Atualização com sucesso e com novo ticker já existente
- Exclusão com sucesso e de ID inexistente
- `buildDashboardMetrics()` com portfólio real: valida `totalInvestido`, `tipoMaiorAlocacao`, `patrimonioTotal`
- `buildDashboardMetrics()` com portfólio vazio: valores zero e fallback "NENHUM"
- `findAll()` retorna lista e chama `repository.findAll()` uma vez
- `deleteAll()` delega ao repository sem lançar exceção

**`AtivoControllerTest`** — controller via `MockMvc` sem subir servidor (17 testes):

- Dashboard retorna view com todos os atributos do `DashboardMetrics`
- Formulário de edição carrega o ativo correto
- Listagem retorna view `ativo-lista` com atributo `ativos`
- Criação: GET `/ativos/novo` retorna formulário com `ativo`, `tipos`, `categorias`
- POST inválido retorna ao formulário (binding `BindingResult`)
- POST com ticker duplicado retorna formulário com `errorMessage`
- POST de atualização válido redireciona para `/ativos`
- PUT com validação inválida retorna ao formulário
- PUT com ticker duplicado retorna formulário com `errorMessage`
- Exclusão redireciona para `/ativos`
- **`@ParameterizedTest`**: 4 combinações de campos inválidos (ticker/nome vazio ou em branco)
- **`@ParameterizedTest`**: múltiplos IDs inexistentes → handler global retorna view `error`

**`AtivoFinanceiroTest`** — modelo isolado (7 testes):

- Cálculo de preço médio para valores normais
- Retorno `BigDecimal.ZERO` para `quantidade == 0.0`
- Retorno `BigDecimal.ZERO` para `quantidade == null`
- `NoArgsConstructor` + todos os setters e getters
- `AllArgsConstructor` com todos os campos
- `equals()` e `hashCode()`: igualdade, desigualdade, reflexividade, null, tipo errado
- `toString()`: contém ticker, nome e tipo do ativo

**`GerenciadorExcecoesGlobalTest`** — handlers de exceção (4 testes):

- `handleNotFound`: view `error` com `errorMessage` correto
- `handleDuplicate`: view `error` com `errorMessage` correto
- `handleGeneral`: view `error` com mensagem genérica e segura — sem expor detalhes internos
- `handleNoResourceFound`: completa sem lançar exceção (suprime log de estático não encontrado)

**`HomeControllerTest`** — controller raiz (1 teste):

- GET `/` retorna redirecionamento 3xx para `/ativos/dashboard`

**`SaikooApplicationTest`** — contexto Spring (2 testes):

- `contextLoads()`: contexto Spring completo sobe sem erros
- `mainMethodStartsApplication()`: `SaikooApplication.main(new String[]{})` executa sem exceção

### 4.2. Testes de Integração com H2

**`AtivoFinanceiroRepositoryTest`** — integração com H2 real via `@DataJpaTest` (7 testes):

- `findByTicker` encontra ativo existente
- `findByTicker` retorna empty para ticker inexistente
- `existsByTicker` retorna true para ticker existente
- `existsByTicker` retorna false para ticker inexistente
- Persistência e recuperação de ativo completo
- Unicidade de ticker: inserção duplicada lança constraint violation
- Exclusão por ID

### 4.3. Cenários Adversos — `CenariosAdversosTest` (8 testes)

Testes de robustez que simulam condições adversas reais:

| Cenário                         | Técnica                    | Resultado esperado                               |
| ------------------------------- | -------------------------- | ------------------------------------------------ |
| Falha do repositório (timeout)  | `doThrow` no mock          | Exceção propagada sem supressão silenciosa       |
| Latência de rede                | `@Timeout(5)` JUnit 5      | Operação completa em menos de 5 segundos         |
| SQL injection no ticker         | String literal com payload | JPA prepared statements — banco não afetado      |
| Payload XSS no nome             | Script tag no valor         | Valor salvo sem modificação — escaping no Thymeleaf |
| Ticker com 500 caracteres       | Geração de string longa    | Service não lança exceção por comprimento        |
| Volume: 50 requisições seguidas | Loop no teste              | Comportamento consistente e determinístico       |
| Fail-fast na exclusão           | ID inexistente             | `deleteById` nunca chamado quando não existe     |
| Valor investido zero            | `BigDecimal.ZERO`          | Aceito como válido (`@PositiveOrZero`)           |

### 4.4. Property-Based Testing com Jqwik — `AtivoFinanceiroPropriedadeTest` (4 propriedades × 1.000 tentativas)

Fuzz testing com geração automática de centenas de combinações por invariante:

- **Propriedade 1 — Determinismo:** Para qualquer `valorInvestido` ∈ [1, 1.000.000] e `quantidade` ∈ [0,1, 1.000], `getPrecoMedio()` deve sempre retornar `valorInvestido / quantidade` com 2 casas decimais.
- **Propriedade 2 — Positividade (double):** Para qualquer combinação de valores positivos em double, `getPrecoMedio()` nunca pode ser negativo.
- **Propriedade 3 — Positividade (BigDecimal):** Mesma invariante com `BigDecimal` arbitrário, eliminando problemas de precisão de ponto flutuante.
- **Propriedade 4 — Zero seguro:** Para qualquer `valorInvestido` positivo, `quantidade == 0.0` sempre retorna `BigDecimal.ZERO` — estado seguro para entidades provisórias durante binding.

### 4.5. Testes E2E com Selenium — Page Object Model

```
selenium/
├── AtivoSeleniumTest.java          # Orquestração dos casos de teste
└── pageobjects/
    ├── AtivoListaPage.java         # Interações na página de listagem
    └── AtivoFormPage.java          # Interações no formulário de cadastro/edição
```

**Casos de teste:**

| Teste                                      | Tipo           | Descrição                                                                              |
| ------------------------------------------ | -------------- | -------------------------------------------------------------------------------------- |
| `shouldRegisterNewAsset`                   | Fluxo feliz    | Cadastra ativo e valida toast de sucesso + presença na tabela de listagem              |
| `shouldEditAsset`                          | Fluxo feliz    | Edita ativo via formulário e valida nome alterado na listagem                          |
| `shouldDeleteAsset`                        | Fluxo feliz    | Exclui ativo e confirma ausência na tabela após exclusão                               |
| `shouldVisitDashboardWithCharts`           | Integridade    | Popula banco, acessa dashboard e verifica presença de `lineChart`, `barChart`, comparativos |
| `shouldShowErrorForDuplicateTicker`        | Teste negativo | Tenta cadastrar ticker duplicado e valida `errorMessage` no formulário                 |
| `shouldMaintainSessionCookieAfterRedirect` | Cookie/Sessão  | Verifica que `JSESSIONID` persiste no ciclo POST → redirect → GET                     |

**Técnicas aplicadas:**

- `WebDriverWait` + `ExpectedConditions` — zero `Thread.sleep` hardcoded nos fluxos de negócio
- Scroll via `JavascriptExecutor` para elementos fora do viewport
- Screenshot automática ao final de cada teste (sucesso ou falha) em `src/test/resources/screenshots/`
- `WebDriverManager` — download e configuração automática do ChromeDriver sem dependência manual
- Leitura explícita de cookies: `JSESSIONID` via `driver.manage().getCookieNamed()`
- `@BeforeEach` / `@AfterEach` garantem isolamento: banco limpo via `deleteAll()` antes de cada teste

---

## 5. Cenários Adversos e Técnicas de Robustez

### Fail-Fast

O sistema identifica entradas inválidas no ponto mais próximo possível da origem:

- **Bean Validation** (`@NotBlank`, `@Positive`, `@PastOrPresent`) no modelo — valida antes de qualquer processamento
- **BindingResult no controller** — erros de binding retornam ao formulário imediatamente sem chegar ao service
- **Exceções de domínio no service** — `RecursoNaoEncontradoException` lançada antes de qualquer operação de escrita, impedindo `deleteById` em IDs inexistentes

### Fail-Gracefully

O sistema responde de forma segura quando algo inesperado ocorre:

- `GerenciadorExcecoesGlobal.handleGeneral()` captura qualquer `Exception` e retorna mensagem genérica ao usuário sem expor stacktrace, nome de classe ou detalhes de infraestrutura
- Exceções de recursos estáticos não encontrados (`NoResourceFoundException`) são suprimidas silenciosamente — não chegam ao log de erros da aplicação

### Segurança de Dados

- **SQL injection**: JPA usa prepared statements. Strings com payloads SQL são persistidas como literais — o banco não executa o payload.
- **XSS**: Thymeleaf aplica escaping automático em `th:text`. Scripts injetados no nome do ativo são renderizados como texto, não como HTML.
- **Exposição de informações**: stacktraces e mensagens de exceção nunca chegam à view. O handler global intercepta antes.

---

## 6. Cobertura JaCoCo

A configuração do JaCoCo no `pom.xml` aplica regra de cobertura mínima de **85% de linhas** sobre o bundle completo, com exclusões para classes sem lógica testável:

| Classe excluída                                | Motivo                                    |
| ---------------------------------------------- | ----------------------------------------- |
| `SaikooApplication`                            | Boilerplate Spring Boot (`main` method)   |
| `AtivoFinanceiro$TipoAtivo`                    | Enum gerado — sem lógica de negócio       |
| `AtivoFinanceiro$CategoriaAtivo`               | Enum gerado — sem lógica de negócio       |
| `AtivoFinanceiro$AtivoFinanceiroBuilder`        | Builder gerado pelo Lombok                |

**Resultado por pacote (última execução):**

| Pacote                           | Cobertura de Linhas |
| -------------------------------- | ------------------- |
| `com.infnet.financas`            | 100%                |
| `com.infnet.financas.controller` | 100%                |
| `com.infnet.financas.service`    | 100%                |
| `com.infnet.financas.exception`  | 100%                |
| `com.infnet.financas.model`      | 86%                 |
| **Check (bundle excl. gerado)**  | **PASS ≥ 85%**      |

O pacote `model` no relatório inclui os enums (`TipoAtivo` com 10 valores, `CategoriaAtivo` com 4 valores) que possuem bytecode gerado não coberto por testes — por isso aparece em 86% no relatório. O check do JaCoCo exclui essas classes e passa com margem.

---

## 7. Justificativas Técnicas

### `DashboardMetrics` como Java record

Extrair os cálculos do dashboard para um record imutável no service elimina a necessidade de múltiplas chamadas ao banco, centraliza os cálculos em um único ponto e mantém o controller sem lógica de negócio — Single Responsibility aplicado de forma concreta. O record garante imutabilidade estrutural sem código adicional.

### CSS e JS extraídos para `static/`

Templates HTML não devem conter estilos ou scripts. A extração para `saikoo.css` e `dashboard-charts.js` reduz `layout.html` de ~850 para ~45 linhas e `dashboard.html` de ~776 para ~40 linhas. Separação de responsabilidades com impacto direto na legibilidade e manutenibilidade.

### Arquitetura de componentes com Thymeleaf Fragments

`templates/components/` organiza cada fragmento com responsabilidade única e nome descritivo. Mudanças em um componente não afetam os demais. O dashboard.html compõe quatro componentes por referência — nenhum HTML duplicado.

### Jqwik em vez de testes manuais de borda

Testes baseados em propriedades geram automaticamente 1.000 combinações por invariante, incluindo valores extremos que testes manuais raramente cobrem. O resultado é uma cobertura de comportamento mais ampla com menos código de teste escrito manualmente.

### Page Object Model no Selenium

Encapsula toda a lógica de interação com a UI em `AtivoFormPage` e `AtivoListaPage`. Mudanças nos seletores afetam apenas o Page Object correspondente — os métodos de teste permanecem estáveis e legíveis. Esperas explícitas via `WebDriverWait` eliminam `Thread.sleep` nos fluxos de negócio.

### H2 em memória com `@DataJpaTest`

Elimina dependência de infraestrutura externa nos testes de integração. `@DataJpaTest` sobe apenas o contexto JPA mínimo com banco real, garantindo SQL verdadeiro (constraints, unique, índices) sem o overhead de um servidor de banco completo. Ambiente limpo e reproduzível em qualquer máquina.

---

## 8. Como Executar

**Pré-requisitos:** Java 21+, Maven 3.9+, Google Chrome instalado (para testes Selenium)

```bash
# Iniciar a aplicação
mvn spring-boot:run

# Executar suíte completa de testes + relatório JaCoCo
mvn clean verify

# Executar apenas testes unitários (sem Selenium)
mvn test -Dtest="!AtivoSeleniumTest"

# Acessar a aplicação
# http://localhost:8080/ativos/dashboard    — Dashboard financeiro
# http://localhost:8080/ativos             — Gestão de Ativos
# http://localhost:8080/h2-console         — Console H2 (dev)
```

**Artefatos gerados após `mvn clean verify`:**

| Artefato                             | Descrição                         |
| ------------------------------------ | --------------------------------- |
| `target/site/jacoco/index.html`      | Relatório de cobertura JaCoCo     |
| `src/test/resources/screenshots/`    | Screenshots dos testes Selenium   |
| `logs/saikoo.log`                    | Log da aplicação                  |

---

## 9. Referências

- MARTIN, Robert C. _Clean Code: A Handbook of Agile Software Craftsmanship_. 2. ed. Prentice Hall, 2008.
- FOWLER, Martin. _Refactoring: Improving the Design of Existing Code_. 2. ed. Addison-Wesley, 2018.
- Spring Boot Reference Documentation: https://docs.spring.io/spring-boot/docs/3.3.0/reference/html/
- Selenium WebDriver Documentation: https://www.selenium.dev/documentation/webdriver/
- Jqwik User Guide: https://jqwik.net/docs/current/user-guide.html
- JaCoCo Documentation: https://www.jacoco.org/jacoco/trunk/doc/
- Bootstrap 5 Documentation: https://getbootstrap.com/docs/5.3/
- Chart.js Documentation: https://www.chartjs.org/docs/latest/

---

**Autor:** André Luis Becker
**Licença:** MIT
