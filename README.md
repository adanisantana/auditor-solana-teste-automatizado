# Auditor Solana — Testes Automatizados

## Visão Geral

O projeto testa o Auditor de Contas Solana Devnet, uma aplicação desktop Java Swing, e valida no navegador páginas de contas do Solana Explorer na Devnet. A suíte combina testes funcionais da interface e das consultas RPC com testes E2E web.

## Stack e Ferramentas

- Java 21 e Maven.
- JUnit Jupiter 5.11.4 para os testes Java.
- AssertJ Swing 3.17.1 e AssertJ Core 3.26.3 para interação e verificações da interface Swing.
- Awaitility 4.2.2 para aguardar operações assíncronas.
- `com.mmorrell:solanaj` 1.28.0 para integração RPC da aplicação.
- TypeScript e Playwright Test (`@playwright/test` ^1.65.1) para os testes E2E; `@types/node` ^26.6.11.
- Chromium é o único projeto de navegador habilitado em `playwright.config.ts`.

## Estrutura de Diretórios

```text
.
└── auditor-solana/
    ├── e2e/
    │   └── solana-explorer.spec.ts
    ├── src/
    │   ├── main/java/org/example/   # Aplicação
    │   └── test/java/org/example/   # Testes Swing e SwingDispatchRobot
    ├── package.json
    ├── package-lock.json
    ├── playwright.config.ts
    └── pom.xml
```

Não há Page Objects ou fixtures próprios: os testes Playwright usam diretamente a `page` fornecida pelo framework. O teste Swing usa um servidor HTTP local simulado para responder às chamadas RPC.

## Estratégia e Cobertura de Testes

- **Desktop (JUnit 5):** oito cenários funcionais na classe `AuditorSolanaFunctionalTest`. Cobrem estado inicial e componentes, entrada vazia ou inválida, prevenção de clique duplicado e responsividade, consulta de contas com saldo positivo ou zero, abertura do Explorer e falha de conectividade RPC. As chamadas RPC funcionais são isoladas por um servidor HTTP local; o caso de indisponibilidade usa uma porta local fechada.
- **Web E2E (Playwright):** dois cenários em `e2e/solana-explorer.spec.ts`, para contas com saldo positivo e saldo zero na Devnet. Verificam URL, título e conteúdo relevante da página.
- O Playwright está configurado para executar em paralelo, gerar relatório HTML e capturar trace na primeira repetição. Retries são habilitados apenas em CI.

## Pré-requisitos e Instalação

1. Instale o JDK 21, Maven, Node.js e npm.
2. Clone o repositório incluindo o submódulo que contém a aplicação e os testes:

   ```sh
   git clone --recurse-submodules https://github.com/adanisantana/auditor-solana-teste-automatizado.git
   cd auditor-solana-teste-automatizado/auditor-solana
   ```

3. Instale as dependências Java e execute os testes Maven:

   ```sh
   mvn test
   ```

4. Instale as dependências Node.js e o navegador configurado:

   ```sh
   npm ci
   npx playwright install chromium
   ```

## Como Executar os Testes

Execute os comandos a partir do diretório `auditor-solana`. O `package.json` não define scripts; os comandos Playwright abaixo usam sua CLI diretamente.

**Testes Java (JUnit/Swing):**

```sh
mvn test
```

Para executar apenas a classe de testes funcionais:

```sh
mvn -Dtest=AuditorSolanaFunctionalTest test
```

Os resultados do Surefire são gravados em `target/surefire-reports/`. Esses testes interagem com a interface Swing.

**Testes web (Playwright/Chromium):**

```sh
# Headless (padrão do Playwright)
npx playwright test

# Com interface gráfica
npx playwright test --headed

# Arquivo E2E específico
npx playwright test e2e/solana-explorer.spec.ts

# Cenário cujo título contém o texto indicado
npx playwright test -g "saldo positivo"

# Abrir o relatório HTML após a execução
npx playwright show-report
```

O relatório HTML é gerado em `playwright-report/`.
