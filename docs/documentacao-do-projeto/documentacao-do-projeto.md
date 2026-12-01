# Documentação do Projeto: Auditor de Contas Solana

Este documento consolida a análise técnica e a visão de negócios do projeto **Auditor Solana**, detalhando o funcionamento da aplicação, regras de negócio, arquitetura, requisitos e oportunidades de evolução.

---

## 1. Visão Executiva e de Negócios

### 1.1 O que é a aplicação?
O **Auditor Solana** funciona como um **consultor de extrato e auditoria instantânea** para a blockchain **Solana** (uma das maiores redes de ativos digitais e contratos inteligentes do mundo).

No ambiente bancário tradicional, conferir um recebimento ou patrimônio exige consultar o extrato da conta bancária. No universo da tecnologia blockchain, não existem agências nem intermediários: as transações e contas ficam registradas em um livro-razão público e inviolável. O Auditor Solana conecta-se diretamente a essa base de dados descentralizada para verificar em tempo real se determinada conta existe, qual seu saldo exato e em qual bloco da rede a informação está registrada.

### 1.2 Problemas que a ferramenta resolve

| Problema de Negócio | Solução da Ferramenta |
| :--- | :--- |
| **Insegurança em transações cripto:** Dúvida se uma carteira parceira realmente possui fundos ou se um pagamento foi liquidado. | **Consulta direta à fonte oficial:** Conexão direta com os nós validadores oficiais da rede, sem depender de intermediários. |
| **Complexidade técnica dos dados brutos:** Dados em blockchain são expressos em formatos complexos e frações monetárias técnicas. | **Interface visual simplificada:** Traduz termos e valores técnicos em um relatório limpo e acessível para qualquer analista. |
| **Necessidade de validação de auditoria e compliance:** Necessidade de comprovação externa de dados de contas. | **Atalho de conferência pública:** Disponibiliza acesso imediato ao explorador oficial da Solana com um único clique. |

### 1.3 Fluxo da Jornada do Usuário

```
[ Usuário insere o endereço da carteira ]
                  ⬇️
[ Clica em "Auditar Conta" ]
                  ⬇️
[ O sistema bloqueia novos cliques para evitar duplicidade ]
                  ⬇️
[ Consulta em tempo real na rede da Solana ]
                  ⬇️
[ Exibe o Relatório com Saldo em SOL e Bloco registrado ]
                  ⬇️
[ Libera o botão para conferir no Solana Explorer ]
```

---

## 2. Como a Aplicação Funciona (Arquitetura Técnica)

### 2.1 Arquitetura Geral
A aplicação adota uma arquitetura **monolítica desktop client-side** simplificada, desenvolvida em **Java (Swing)** e estruturada na classe `org.example.DemoSolana`.

```mermaid
flowchart TD
    User([Usuário]) -->|Insere Endereço Base58| UI[Interface Gráfica - Swing EDT]
    UI -->|Clique em 'Auditar Conta'| Worker[Thread Secundária em Background]
    Worker -->|1. Validação Base58| PK[SolanaJ: PublicKey]
    Worker -->|2. getSlot & getBalance| RPC[Solana Devnet RPC Client]
    RPC -->|Consulta nós validadores| SolanaNet[(Blockchain Solana Devnet)]
    SolanaNet -->|Retorno de Lamports e Slot| RPC
    RPC -->|Dados Brutos| Worker
    Worker -->|Cálculo Lamports -> SOL| Worker
    Worker -->|Atualização de Estado via invokeLater| UI
    UI -->|Exibe Relatório| User
    UI -->|Clique em 'Abrir Explorer'| Browser([Navegador Padrão do SO])
```

### 2.2 Componentes e Integrações
1. **Interface Gráfica (UI):**
   - Construída sobre a biblioteca padrão `javax.swing` com paleta de cores personalizada (branco, preto e roxo `#6E46FF`).
   - A execução visual ocorre na *Event Dispatch Thread* (EDT) via `SwingUtilities.invokeLater` para garantir a estabilidade da interface.
2. **Camada de Conectividade RPC (`SolanaJ`):**
   - Utiliza a biblioteca `com.mmorrell:solanaj` para estabelecer conexão via JSON-RPC HTTPS com a rede de testes oficial da Solana (`Cluster.DEVNET`).
3. **Gerenciamento de Concorrência (Threads):**
   - Toda comunicação de rede é executada em uma **Thread secundária dedicada** (`new Thread(...).start()`), impedindo que a interface gráfica congele ou pare de responder durante as consultas aos servidores.

---

## 3. Regras de Negócio e Validações

### 3.1 Validação de Entrada
* **Obrigatoriedade de Preenchimento:** Se o usuário tentar auditar com o campo vazio ou apenas com espaços, o sistema interrompe a operação e exibe um alerta: *"Por favor, digite um endereço."*
* **Integridade da Chave Pública (Base58):** A chave digitada é validada pelo construtor `PublicKey(endereco)`. Se houver caracteres inválidos ou comprimento divergente da especificação da Solana, o sistema captura a exceção e emite mensagem clara: *"O endereço digitado não é uma chave Base58 válida da Solana."*

### 3.2 Conversão Monetária (Lamports para SOL)
* Na Solana, o valor nativo é registrado em **Lamports** (a menor fração indivisível da rede, análoga aos centavos ou satoshis):
  $$1 \text{ SOL} = 1.000.000.000 \text{ Lamports } (10^9)$$
* A aplicação realiza a conversão matemática exata:
  $$\text{saldoSol} = \frac{\text{saldoLamports}}{1.000.000.000,0}$$

### 3.3 Máquina de Estados da Interface
* **Estado Inicial:** Botão *Auditar Conta* ativo; botão *Abrir no Solana Explorer* desativado; área de relatório exibe mensagem orientativa.
* **Estado de Consulta (Carregando):** Botão *Auditar Conta* desativado para evitar sobrecarga ou duplicidade de requisições; texto de status atualizado para *"Consultando nós validadores da Solana Devnet..."*.
* **Estado de Sucesso:** Botão *Auditar Conta* reativado; botão *Abrir no Solana Explorer* habilitado; relatório preenchido com Endereço, Bloco/Slot atual e Saldo Real em SOL.
* **Estado de Erro:** Botão *Auditar Conta* reativado; botão *Abrir no Solana Explorer* permanece desabilitado; mensagem descritiva de erro exibida no relatório.

---

## 4. Requisitos do Sistema

### 4.1 Requisitos Funcionais (RF)
* **[RF01] Entrada de Dados:** Campo de texto para inserção manual ou colagem de chave pública Solana.
* **[RF02] Consulta On-chain:** Busca em tempo real de saldo da conta diretamente nos nós validadores.
* **[RF03] Identificação de Bloco:** Exibição do slot/bloco de validação no momento da leitura.
* **[RF04] Conversão Automática:** Cálculo transparente de lamports para moeda cheia (SOL).
* **[RF05] Acesso ao Explorador Web:** Botão que abre a URL oficial `https://explorer.solana.com/address/<endereco>?cluster=devnet` no navegador padrão do sistema.
* **[RF06] Tratamento de Exceções:** Diferenciação visual entre erros de sintaxe de chave e problemas de conexão/rede.

### 4.2 Requisitos Não Funcionais (RNF)
* **Ambiente de Execução:** Java Runtime Environment (JRE/JDK 21 ou superior com suporte a componentes Desktop).
* **Dependências de Software:**
  * `com.mmorrell:solanaj:1.28.0` (SDK de integração Solana).
  * `okhttp3` / `okio` (transporte HTTP/JSON).
  * `jackson-databind` (desserialização dos payloads RPC).
  * `bouncycastle` / `bitcoinj` (criptografia e codificação Base58).
* **Conectividade Externa:** Acesso à internet via HTTPS (porta 443) para o endpoint `https://api.devnet.solana.com`.
* **Segurança e Privacidade:** Operação exclusivamente de **leitura pública** (não manipula chaves privadas, senhas nem autoriza transações de saída de saldo).

---

## 5. Limitações e Oportunidades de Evolução (Roadmap de Negócio)

1. **Seletor de Ambiente (Devnet / Mainnet):**
   * *Atual:* O sistema opera fixo na rede de testes (`Cluster.DEVNET`), sem valores monetários reais.
   * *Oportunidade:* Permitir alternar dinamicamente entre ambiente de simulação (**Devnet**) e ambiente com saldo real (**Mainnet**).
2. **Exportação de Relatórios e Auditoria:**
   * *Oportunidade:* Adicionar funcionalidade para gerar comprovantes em **PDF** ou planilhas **Excel** para fins contábeis e de conformidade (*compliance*).
3. **Conversão Cambial para Moedas Fiduciárias (BRL / USD):**
   * *Oportunidade:* Integrar APIs de cotação em tempo real para exibir o equivalente financeiro em Reais (R$) ou Dólares (US$).
4. **Histórico Local e Favoritos:**
   * *Oportunidade:* Salvar carteiras frequentemente consultadas e manter um histórico local de consultas recentes.
