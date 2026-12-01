# Relatório de Execução dos Testes Automatizados - Auditor Solana

**Projeto:** Auditor de Contas Solana Devnet (`org.example.DemoSolana`)  
**Arquitetura da Suíte:** Híbrida (Java Swing via JUnit 5 + AssertJ Swing + Awaitility | Web E2E via Playwright TypeScript)  
**Data da Execução:** 01/12/2026  
**Ambiente:** Windows 11 | JDK 21.0.6 (Maven 3.9.9) | Playwright `1.65.1` (Chromium)  
**Especificação de Origem:** [casos-de-teste.md](file:///c:/Users/maria/Downloads/Projeto%20automação%20-%20Solano/docs/casos-de-teste/casos-de-teste.md)  

---

## 1. Resumo Executivo

| Camada | Ferramentas | Cenários / Testes | Passou | Falhou | Ignorados | Tempo Total | Status |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Desktop (Java Swing)** | JUnit 5 + AssertJ Swing + Awaitility | 8 (`CT001`–`CT008`) | 8 | 0 | 0 | `8.449 s` | ✅ **Aprovado** |
| **Web E2E (Solana Explorer)** | Playwright (`@playwright/test`) | 2 (`CT007` Positivo & Zerado) | 2 | 0 | 0 | `4.0 s` | ✅ **Aprovado** |
| **Total Consolidado** | **Suíte Híbrida** | **10** | **10** | **0** | **0** | — | ✅ **100% Aprovado** |

---

## 2. Resultados Detalhados — Camada Desktop (Java Swing)

**Classe de Teste:** [AuditorSolanaFunctionalTest.java](file:///c:/Users/maria/Downloads/Projeto%20automação%20-%20Solano/auditor-solana/src/test/java/org/example/AuditorSolanaFunctionalTest.java)  
**Adaptador EDT:** [SwingDispatchRobot.java](file:///c:/Users/maria/Downloads/Projeto%20automação%20-%20Solano/auditor-solana/src/test/java/org/example/SwingDispatchRobot.java)  
**Relatório XML Surefire:** [TEST-org.example.AuditorSolanaFunctionalTest.xml](file:///c:/Users/maria/Downloads/Projeto%20automação%20-%20Solano/auditor-solana/target/surefire-reports/TEST-org.example.AuditorSolanaFunctionalTest.xml)  

> [!NOTE]
> Para garantir execução determinística sem bloqueios por *rate limit* (`HTTP 429`) ou isolamento de rede, os testes desktop utilizam um servidor `HttpServer` local embutido respondendo JSON-RPC Solana (`getSlot` e `getBalance`) ao `RpcClient` real da biblioteca `solanaj`.

| ID | Método de Teste | Descrição Validada | Tempo | Status |
| :--- | :--- | :--- | :---: | :---: |
| **CT001** | `ct001_validarEstadoInicialEComponentes` | Título `"Auditor de Contas Solana Devnet"`, dimensões `620x420`, rótulo `lblInstrucao`, campo `txtEndereco` vazio, `areaResultado` não editável com texto inicial, `btnAuditar` habilitado e `btnAbrirExplorer` desabilitado. | `0.623 s` | ✅ **Passou** |
| **CT002** | `ct002_bloquearConsultaCampoVazioOuEspacos` | Modal `JOptionPane` exibindo `"Por favor, digite um endereço."` para campo vazio e para espaços (`"     "`), zero chamadas RPC disparadas, relatório preservado e `btnAbrirExplorer` desabilitado. | `2.095 s` | ✅ **Passou** |
| **CT003** | `ct003_rejeitarChavePublicaBase58Invalida` | Rejeição de `"chaveInvalida001!@#"` e `"ABC123"` com a mensagem exata `"O endereço digitado não é uma chave Base58 válida da Solana."`, reativação de `btnAuditar` e `btnAbrirExplorer` desabilitado. | `0.848 s` | ✅ **Passou** |
| **CT004** | `ct004_validarBloqueioCliqueDuploEResponsividade` | Bloqueio imediato de `btnAuditar` (`requireDisabled()`), exibição da mensagem de consulta, tentativa de clique duplicado ignorada (apenas `1 getSlot + 1 getBalance`), redimensionamento fluido da janela durante espera (`CountDownLatch`) e reabilitação automática ao término. | `1.016 s` | ✅ **Passou** |
| **CT005** | `ct005_consultarContaValidaSaldoPositivo` | Consulta da conta `TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA` (`528355147` slot, `20_518_277_857` lamports → `20.518277857 SOL`), exibição do relatório completo e habilitação de `btnAbrirExplorer`. | `0.712 s` | ✅ **Passou** |
| **CT006** | `ct006_consultarContaValidaSaldoZerado` | Consulta da conta `4ND1mBQtrMJVYVfKf2PJy9NZUZdTA355FkUepV5d7yC3` (`528355200` slot, `0` lamports → `0.0 SOL`), confirmação de auditoria e habilitação de `btnAbrirExplorer`. | `0.728 s` | ✅ **Passou** |
| **CT007** | `ct007_acionarAberturaSolanaExplorer` | Geração exata da URI `https://explorer.solana.com/address/TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA?cluster=devnet` (sem `<endereco>` literal) e exibição do modal `"Erro ao abrir link: ..."` em falha do navegador do SO. | `0.991 s` | ✅ **Passou** |
| **CT008** | `ct008_tratarFalhaConectividadeRpc` | Conexão direcionada a porta TCP fechada, exibição de `"Não foi possível auditar."`, `"Verifique sua conexão ou o endereço."` e `"Detalhe: ..."`, reativação de `btnAuditar` e `btnAbrirExplorer` desabilitado. | `1.266 s` | ✅ **Passou** |

**Comando utilizado:**
```powershell
.\apache-maven-3.9.9\bin\mvn.cmd -f auditor-solana\pom.xml "-Dmaven.repo.local=c:\Users\maria\Downloads\Projeto automação - Solano\.m2-local" -o test
```

---

## 3. Resultados Detalhados — Camada Web E2E (Playwright)

**Arquivo de Teste:** [solana-explorer.spec.ts](file:///c:/Users/maria/Downloads/Projeto%20automação%20-%20Solano/auditor-solana/e2e/solana-explorer.spec.ts)  
**Configuração:** [playwright.config.ts](file:///c:/Users/maria/Downloads/Projeto%20automação%20-%20Solano/auditor-solana/playwright.config.ts) (`testDir: './e2e'`, projeto `chromium`)  
**Relatório HTML Gerado:** [index.html](file:///c:/Users/maria/Downloads/Projeto%20automação%20-%20Solano/auditor-solana/playwright-report/index.html)  

| Cenário Web (Playwright / Chromium) | URL Validada | Verificações Realizadas | Status |
| :--- | :--- | :--- | :---: |
| **Conta válida com saldo positivo na Devnet** | `https://explorer.solana.com/address/TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA?cluster=devnet` | URL sem placeholder `<endereco>`, título da página, botão `Cluster: Devnet`, endereço visível, `Balance (SOL)` e heading `Program Account`. | ✅ **Passou** |
| **Conta válida com saldo zerado na Devnet** | `https://explorer.solana.com/address/4ND1mBQtrMJVYVfKf2PJy9NZUZdTA355FkUepV5d7yC3?cluster=devnet` | URL sem placeholder `<endereco>`, título da página, botão `Cluster: Devnet`, endereço visível, `Balance (SOL)` e texto `Account does not exist`. | ✅ **Passou** |

**Comando utilizado:**
```powershell
cd auditor-solana; npx playwright test
```

---

## 4. Observações Técnicas Registradas

1. **Massa de Dados na Devnet:** Durante a validação prévia na rede Solana Devnet (`https://api.devnet.solana.com`), verificou-se que a conta `4ND1mBQtrMJVYVfKf2PJy9NZUZdTA355FkUepV5d7yC3` (citada como exemplo no `CT005` do plano de testes) encontra-se atualmente com saldo `0` lamports (`0.0 SOL`). Por isso, adotou-se `TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA` (`20.518277857 SOL`) para o cenário de saldo positivo (`CT005` e `CT007`) e `4ND1mBQtrMJVYVfKf2PJy9NZUZdTA355FkUepV5d7yC3` para o cenário de saldo zerado (`CT006`).
2. **Arquivos Alterados/Criados na Aplicação e Suíte:**
   - [DemoSolana.java](file:///c:/Users/maria/Downloads/Projeto%20automação%20-%20Solano/auditor-solana/src/main/java/org/example/DemoSolana.java) — Adição de `setName(...)` nos componentes Swing e método fábrica `createFrame(...)`.
   - [pom.xml](file:///c:/Users/maria/Downloads/Projeto%20automação%20-%20Solano/auditor-solana/pom.xml) — Dependências JUnit 5, AssertJ Swing, AssertJ Core, Awaitility e Surefire para JDK 21.
   - [playwright.config.ts](file:///c:/Users/maria/Downloads/Projeto%20automação%20-%20Solano/auditor-solana/playwright.config.ts) — Ajuste de `testDir` para `./e2e`.
