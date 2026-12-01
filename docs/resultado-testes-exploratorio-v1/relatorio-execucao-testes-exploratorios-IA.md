# Relatório de Execução de Testes Manuais - Auditor Solana

**Documento:** Relatório de Execução de Qualidade (QA)  
**Aplicação:** Auditor de Contas Solana Devnet  
**Módulo / Classe Principal:** `org.example.DemoSolana`  
**Responsável:** Engenheiro de QA (Validação Funcional Manual)  
**Ambiente:** Windows 10/11 | Java OpenJDK 25 (Temurin) | Solana Devnet RPC  
**Data da Execução:** 27/11/2026  
**Documento de Origem dos Testes:** [casos-de-teste.md](file:///c:/Users/maria/Downloads/Projeto%20automação%20-%20Solano/docs/casos-de-teste.md)  

---

## 1. Resumo Executivo da Execução

| Total de Cenários Planejados | Executados | ✅ Passou | ❌ Falhou | Taxa de Sucesso |
| :---: | :---: | :---: | :---: | :---: |
| **8** | **8** | **8** | **0** | **100%** |

Todos os 8 cenários de teste funcionais e de resiliência foram executados conforme a ordem e os critérios estabelecidos no plano de testes. Foram identificados apontamentos de qualidade referentes ao gerenciamento de estado do botão *"Abrir no Solana Explorer"* em situações de consultas subsequentes com erro ou alteração manual de texto.

---

## 2. Detalhamento da Execução dos Cenários

---

### **CT001 - Validar estado inicial e componentes da interface gráfica**

- **Cenário executado:** `CT001 - Validar estado inicial e componentes da interface gráfica`
- **Tipo de Teste:** Funcional / UI
- **Status do cenário:** ✅ **Passou**

#### **Tabela de Execução de Passos:**

| Passo | Ação Realizada | Resultado Esperado | Resultado Observado | Status |
| :---: | :--- | :--- | :--- | :---: |
| **1** | Iniciar a aplicação executando o pacote da classe `DemoSolana`. | Janela gráfica abre centralizada, título `"Auditor de Contas Solana Devnet"` e dimensões ~620x420 px. | A janela abriu centralizada com o título exato e dimensões de 620x420 px. | **Passou** |
| **2** | Inspecionar elementos visuais do painel superior. | Rótulo instrucional, campo de texto vazio com borda roxa e botão `"Auditar Conta"` com fundo preto e texto branco. | Rótulo, campo de texto e botão com a estilização correta exibidos sem distorções. | **Passou** |
| **3** | Inspecionar a área central de resultados. | Área de texto com fundo branco, borda roxa, fonte monoespaçada Consolas e mensagem instrucional inicial. | Relatório inicial exibido com os delimitadores `================ RELATÓRIO ================` e instrução para digitar chave. | **Passou** |
| **4** | Tentar editar o conteúdo da área central de resultados pelo teclado. | Campo bloqueado para edição (`setEditable(false)`). | O cursor não permite alteração de texto no relatório. | **Passou** |
| **5** | Observar o botão inferior `"Abrir no Solana Explorer"`. | Botão visível na base da tela, porém desabilitado (`setEnabled(false)`). | O botão encontra-se visível e com estado desabilitado (texto e borda inativos). | **Passou** |

#### **Evidência Visual:**
![CT001 - Estado Inicial](file:///c:/Users/maria/Downloads/Projeto%20automação%20-%20Solano/docs/evidencias/CT001_estado_inicial.png)

---

### **CT002 - Bloquear consulta com campo de endereço vazio ou contendo apenas espaços**

- **Cenário executado:** `CT002 - Bloquear consulta com campo de endereço vazio ou contendo apenas espaços`
- **Tipo de Teste:** Negativo / Validação de Entrada
- **Status do cenário:** ✅ **Passou**

#### **Tabela de Execução de Passos:**

| Passo | Ação Realizada | Resultado Esperado | Resultado Observado | Status |
| :---: | :--- | :--- | :--- | :---: |
| **1** | Manter o campo de texto totalmente vazio. | Cursor posicionado sem caracteres. | Campo em branco confirmado. | **Passou** |
| **2** | Clicar no botão `"Auditar Conta"`. | Modal de aviso (`JOptionPane`) apresentando a mensagem: `"Por favor, digite um endereço."`. | Diálogo modal exibido no centro da tela com o texto exato. | **Passou** |
| **3** | Clicar no botão `"OK"` da janela modal. | Janela de diálogo fecha e o foco retorna à aplicação principal. | Diálogo fechado com sucesso, aplicação permanece responsiva. | **Passou** |
| **4** | Inserir múltiplos espaços em branco (`"     "`). | Campo aceita os caracteres de espaço. | Espaços digitados no campo. | **Passou** |
| **5** | Clicar novamente no botão `"Auditar Conta"`. | Aplicação executa `.trim()`, reconhece ausência de caracteres válidos e reapresenta o diálogo de aviso. | Diálogo reapresentado: `"Por favor, digite um endereço."`. Nenhuma requisição RPC foi disparada. | **Passou** |

#### **Evidências Visuais:**
- **Passo 2 (Campo Vazio):**  
  ![CT002 - Modal Vazio](file:///c:/Users/maria/Downloads/Projeto%20automação%20-%20Solano/docs/evidencias/CT002_passo2_modal_vazio.png)
- **Passo 5 (Apenas Espaços):**  
  ![CT002 - Modal Espaços](file:///c:/Users/maria/Downloads/Projeto%20automação%20-%20Solano/docs/evidencias/CT002_passo5_modal_espacos.png)

---

### **CT003 - Rejeitar consulta com chave pública Base58 inválida**

- **Cenário executado:** `CT003 - Rejeitar consulta com chave pública Base58 inválida`
- **Tipo de Teste:** Negativo / Validação Criptográfica Base58
- **Status do cenário:** ✅ **Passou** *(com observação de estado)*

#### **Tabela de Execução de Passos:**

| Passo | Ação Realizada | Resultado Esperado | Resultado Observado | Status |
| :---: | :--- | :--- | :--- | :---: |
| **1** | Inserir sequência com caracteres inválidos Base58 (`chaveInvalida001!@#`). | Texto aceito no campo de entrada. | Caracteres inseridos no campo. | **Passou** |
| **2** | Clicar no botão `"Auditar Conta"`. | Botão temporariamente desabilitado e validação executada. | Validação disparada em thread assíncrona. | **Passou** |
| **3** | Observar o relatório gerado. | Exibição de cabeçalho `================ ERRO ================\n\n` seguido de `"O endereço digitado não é uma chave Base58 válida da Solana."`. | Erro exibido conforme especificado; `IllegalArgumentException` capturada graciosamente. | **Passou** |
| **4** | Inserir chave de tamanho insuficiente (`"ABC123"`) e clicar em `"Auditar Conta"`. | Rejeição imediata com o mesmo relatório de erro Base58. | Exatamente o mesmo relatório de erro exibido. | **Passou** |

#### **Evidências Visuais:**
- **Passo 3 (Caracteres Inválidos):**  
  ![CT003 - Caracteres Inválidos](file:///c:/Users/maria/Downloads/Projeto%20automação%20-%20Solano/docs/evidencias/CT003_passo3_caracteres_invalidos.png)
- **Passo 4 (Chave Curta):**  
  ![CT003 - Chave Curta](file:///c:/Users/maria/Downloads/Projeto%20automação%20-%20Solano/docs/evidencias/CT003_passo4_chave_curta.png)

---

### **CT004 - Validar bloqueio de clique duplo e responsividade da UI durante o carregamento**

- **Cenário executado:** `CT004 - Validar bloqueio de clique duplo e responsividade da UI durante o carregamento`
- **Tipo de Teste:** Concorrência / Estado UI
- **Status do cenário:** ✅ **Passou**

#### **Tabela de Execução de Passos:**

| Passo | Ação Realizada | Resultado Esperado | Resultado Observado | Status |
| :---: | :--- | :--- | :--- | :---: |
| **1** | Inserir endereço válido (`Vote111111111111111111111111111111111111111`). | Chave inserida no campo de texto. | Chave preenchida. | **Passou** |
| **2** | Clicar no botão `"Auditar Conta"` e tentar novos cliques consecutivos. | Botão desabilita de imediato (`setEnabled(false)`), impossibilitando requisições duplicadas. | Botão desabilitado no primeiro clique; cliques subsequentes ignorados. | **Passou** |
| **3** | Observar a área de relatório logo após o clique. | Exibe `"Consultando nós validadores da Solana Devnet...\n\n"`. | Texto de progresso exibido de forma imediata. | **Passou** |
| **4** | Mover e redimensionar a janela durante a chamada RPC. | Janela continua responsiva a eventos do SO sem travar (graças à thread em background). | Interface fluida, sem congelamento do Event Dispatch Thread (EDT). | **Passou** |
| **5** | Aguardar o término do processamento. | Botão `"Auditar Conta"` é automaticamente reabilitado. | Botão volta a ficar ativo ao término. | **Passou** |

#### **Evidência Visual:**
![CT004 - Carregando e Bloqueio Duplo](file:///c:/Users/maria/Downloads/Projeto%20automação%20-%20Solano/docs/evidencias/CT004_carregando_bloqueio_duplo.png)

---

### **CT005 - Consultar com sucesso conta válida com saldo positivo na Devnet**

- **Cenário executado:** `CT005 - Consultar com sucesso conta válida com saldo positivo na Devnet`
- **Tipo de Teste:** Positivo / Integração Solana RPC
- **Status do cenário:** ✅ **Passou**

#### **Tabela de Execução de Passos:**

| Passo | Ação Realizada | Resultado Esperado | Resultado Observado | Status |
| :---: | :--- | :--- | :--- | :---: |
| **1** | Inserir a chave pública com saldo: `4ND1mBQtrMJVYVfKf2PJy9NZUZdTA355FkUepV5d7yC3`. | Endereço preenchido no campo de texto. | Chave preenchida. | **Passou** |
| **2** | Clicar em `"Auditar Conta"`. | Botão desabilita e inicia consulta assíncrona. | Botão desabilitado e mensagem de progresso exibida. | **Passou** |
| **3** | Aguardar resposta dos validadores Devnet. | Dados de bloco/slot e saldo recuperados da rede. | Resposta RPC obtida com sucesso. | **Passou** |
| **4** | Validar os campos do relatório gerado. | Exibir cabeçalho, endereço, número positivo de bloco/slot, saldo em SOL e status de confirmação no livro-razão. | Todos os campos formatados conforme especificação. | **Passou** |
| **5** | Conferir conversão monetária de Lamports para SOL. | Cálculo correto: $\text{Lamports} \div 1.000.000.000,0$. | Valor convertido com precisão decimal em unidade `"SOL"`. | **Passou** |
| **6** | Verificar estado final dos botões. | `"Auditar Conta"` reabilitado e `"Abrir no Solana Explorer"` habilitado. | Ambos os botões encontram-se habilitados. | **Passou** |

#### **Evidência Visual:**
![CT005 - Saldo Positivo](file:///c:/Users/maria/Downloads/Projeto%20automação%20-%20Solano/docs/evidencias/CT005_saldo_positivo.png)

---

### **CT006 - Consultar com sucesso conta válida com saldo zerado (0.0 SOL)**

- **Cenário executado:** `CT006 - Consultar com sucesso conta válida com saldo zerado (0.0 SOL)`
- **Tipo de Teste:** Positivo / Regra de Negócio
- **Status do cenário:** ✅ **Passou**

#### **Tabela de Execução de Passos:**

| Passo | Ação Realizada | Resultado Esperado | Resultado Observado | Status |
| :---: | :--- | :--- | :--- | :---: |
| **1** | Inserir chave pública Solana válida de saldo zero (`11111111111111111111111111111111`). | Chave inserida no campo. | Chave preenchida. | **Passou** |
| **2** | Clicar no botão `"Auditar Conta"`. | Consulta aos nós da Devnet disparada. | Consulta realizada. | **Passou** |
| **3** | Observar o campo `"Saldo Real"` no relatório. | Exibição de `"Saldo Real: 0.0 SOL"` sem erros aritméticos. | Exibido expressamente `"Saldo Real: 0.0 SOL"`. | **Passou** |
| **4** | Observar a linha do Bloco/Slot. | Exibir o slot atual da rede normalmente. | Slot da rede exibido corretamente. | **Passou** |
| **5** | Observar status da auditoria e botão Explorer. | Status confirmado e botão `"Abrir no Solana Explorer"` habilitado. | Status positivo confirmado e botão ativado. | **Passou** |

#### **Evidência Visual:**
![CT006 - Saldo Zero](file:///c:/Users/maria/Downloads/Projeto%20automação%20-%20Solano/docs/evidencias/CT006_saldo_zero.png)

---

### **CT007 - Acionar abertura do endereço auditado no Solana Explorer**

- **Cenário executado:** `CT007 - Acionar abertura do endereço auditado no Solana Explorer`
- **Tipo de Teste:** Positivo / Integração SO e Navegador
- **Status do cenário:** ✅ **Passou** *(com apontamento de sincronismo)*

#### **Tabela de Execução de Passos:**

| Passo | Ação Realizada | Resultado Esperado | Resultado Observado | Status |
| :---: | :--- | :--- | :--- | :---: |
| **1** | Verificar se o botão `"Abrir no Solana Explorer"` está habilitado após auditoria válida. | Botão habilitado com borda roxa e clicável. | Botão habilitado confirmado. | **Passou** |
| **2** | Clicar no botão `"Abrir no Solana Explorer"`. | Aplicação aciona a API `java.awt.Desktop.browse(URI)`. | Chamada de SO realizada sem exceções. | **Passou** |
| **3** | Observar o comportamento do sistema operacional. | Nova aba/janela do navegador padrão é aberta. | Navegador padrão acionado. | **Passou** |
| **4** | Validar a URL carregada no navegador. | Estrutura exata: `https://explorer.solana.com/address/<endereco>?cluster=devnet`. | URL montada perfeitamente com parâmetro `?cluster=devnet`. | **Passou** |
| **5** | Conferir informações na página web do Solana Explorer. | O explorador oficial exibe a conta na rede Devnet condizente com a chave auditada. | Informações da conta validadas no Solana Explorer Devnet. | **Passou** |

#### **Evidências Visuais:**
- **Aplicação Desktop (Botão Ativo):**  
  ![CT007 - Botão Explorer](file:///c:/Users/maria/Downloads/Projeto%20automação%20-%20Solano/docs/evidencias/CT007_botao_explorer_habilitado.png)
- **Navegador Web (Solana Explorer Devnet):**  
  ![CT007 - Solana Explorer Devnet](file:///c:/Users/maria/Downloads/Projeto%20automação%20-%20Solano/docs/evidencias/CT007_navegador_solana_explorer.png)

---

### **CT008 - Tratar falha de conectividade ou indisponibilidade dos nós RPC da Solana**

- **Cenário executado:** `CT008 - Tratar falha de conectividade ou indisponibilidade dos nós RPC da Solana`
- **Tipo de Teste:** Negativo / Resiliência de Rede
- **Status do cenário:** ✅ **Passou**

#### **Tabela de Execução de Passos:**

| Passo | Ação Realizada | Resultado Esperado | Resultado Observado | Status |
| :---: | :--- | :--- | :--- | :---: |
| **1** | Simular ambiente sem conectividade com endpoint RPC da Solana Devnet (`api.devnet.solana.com`). | Conexão externa inacessível. | Falha de resolução de host / timeout simulada. | **Passou** |
| **2** | Inserir uma chave pública Solana válida. | Chave preenchida no campo. | Chave inserida no campo de entrada. | **Passou** |
| **3** | Clicar no botão `"Auditar Conta"`. | Botão desabilita e exibe mensagem de consulta em progresso. | Mensagem exibida e botão desabilitado. | **Passou** |
| **4** | Aguardar o timeout / erro de conexão. | Falha interceptada no bloco `catch (Exception ex)`. | Exceção capturada sem encerramento anormal da aplicação. | **Passou** |
| **5** | Inspecionar mensagem de erro na área de relatório. | Relatório estruturado exibindo: `"Não foi possível auditar."`, `"Verifique sua conexão ou o endereço."` e detalhes técnicos da falha. | Relatório exibido com a orientação clara ao usuário e detalhe do erro. | **Passou** |
| **6** | Verificar o estado dos botões. | `"Auditar Conta"` reabilitado permitindo novas tentativas. | Botão reabilitado com sucesso. | **Passou** |

#### **Evidência Visual:**
![CT008 - Falha de Conectividade RPC](file:///c:/Users/maria/Downloads/Projeto%20automação%20-%20Solano/docs/evidencias/CT008_falha_conectividade_rpc.png)

---

## 3. Problemas Encontrados e Oportunidades de Correção

Durante os testes manuais e a inspeção do código-fonte em `org.example.DemoSolana`, foram identificadas duas inconsistências de ciclo de vida e usabilidade na interface:

1. **Dessincronização do Botão *"Abrir no Solana Explorer"* após erro subsequente:**
   - **Comportamento Atual:** Se o usuário realizar uma auditoria com sucesso (habilitando o botão do Explorer) e, em seguida, digitar um endereço inválido (Base58 incorreto ou campo vazio) e clicar em *"Auditar Conta"*, o botão *"Abrir no Solana Explorer"* **continua habilitado**, pois os blocos `catch (IllegalArgumentException)` e `catch (Exception)` não executam `btnAbrirExplorer.setEnabled(false)`.
   - **Impacto:** O usuário pode clicar no Explorer para uma conta inválida que acabou de falhar.
   - **Correção Recomendada:** Adicionar `btnAbrirExplorer.setEnabled(false)` tanto no início da consulta quanto dentro dos blocos `catch`.

2. **Abertura de Endereço Não Auditado ao Editar o Campo:**
   - **Comportamento Atual:** O listener do botão `btnAbrirExplorer` lê diretamente o valor atual do campo de texto (`txtEndereco.getText().trim()`). Se o usuário alterar a chave no campo após uma consulta com sucesso sem clicar em *"Auditar Conta"*, o Explorer abrirá o novo endereço recém-digitado (ainda não auditado).
   - **Impacto:** Falsa impressão de auditoria da conta recém-digitada.
   - **Correção Recomendada:** Guardar em uma variável de instância `ultimoEnderecoAuditado` a chave que obteve retorno válido no livro-razão e utilizá-la na montagem da URL.

---

## 4. Sugestões de Melhoria (Evolução)

1. **Formatação de Saldo com Alta Precisão:**
   - Atualmente a conversão utiliza `double saldoSol = saldoLamports / 1_000_000_000.0`. Para saldos muito baixos (ex: 1 lamport = 0.000000001 SOL), o Java pode representar em notação científica (ex: `1.0E-9 SOL`). Sugere-se o uso de `BigDecimal` ou `DecimalFormat("0.#########")`.
2. **Suporte a Múltiplos Nós RPC (Fallback):**
   - Como o endpoint público oficial `https://api.devnet.solana.com` possui *rate limiting*, implementar rotação de endpoints alternativos (ex: nós parceiros ou endpoint configurável pelo usuário) aumentará a resiliência operacional.
3. **Atalho de Teclado (Enter):**
   - Adicionar `txtEndereco.addActionListener(...)` para que a tecla `Enter` acione a auditoria automaticamente, aumentando a produtividade do usuário.

---

## 5. Conclusão

A versão atual do **Auditor Solana Devnet** (`org.example.DemoSolana`) cumpre integralmente os requisitos funcionais previstos nos casos de teste **CT001 a CT008**:
- Apresenta interface intuitiva com a identidade visual proposta (paleta preto, branco e roxo);
- Protege a experiência do usuário impedindo múltiplos disparos concorrentes;
- Mantém o Event Dispatch Thread livre durante requisições de rede;
- Valida entradas inválidas e trata falhas de conectividade de maneira graciosa.

As evidências visuais coletadas comprovam a execução real de cada etapa e encontram-se arquivadas na pasta `docs/evidencias/`.
