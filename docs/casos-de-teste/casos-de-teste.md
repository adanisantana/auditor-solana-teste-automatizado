# Plano de Casos de Testes Funcionais - Auditor Solana

**Documento:** Casos de Testes Manuais  
**Aplicação:** Auditor de Contas Solana Devnet  
**Módulo / Classe Principal:** `org.example.DemoSolana`  
**Responsável:** Analista de Qualidade Sênior  
**Versão:** 1.0  

---

## 1. Visão Geral e Escopo

Este documento detalha os cenários de testes manuais funcionais para validação do sistema desktop **Auditor Solana**. Os cenários cobrem validações de entrada, estados de interface gráfica (Swing), concorrência e bloqueio de cliques duplos, integração RPC com a rede Solana Devnet, conversão monetária e tratamento de exceções.

---

## 2. Matriz de Casos de Teste

| Identificador | Título do Cenário | Tipo de Teste |
| :--- | :--- | :--- |
| **CT001** | Validar estado inicial e componentes da interface gráfica | Funcional / UI |
| **CT002** | Bloquear consulta com campo de endereço vazio ou contendo apenas espaços | Negativo / Validação |
| **CT003** | Rejeitar consulta com chave pública Base58 inválida | Negativo / Validação |
| **CT004** | Validar bloqueio de clique duplo e responsividade da UI durante o carregamento | Concorrência / Estado UI |
| **CT005** | Consultar com sucesso conta válida com saldo positivo na Devnet | Positivo / Integração |
| **CT006** | Consultar com sucesso conta válida com saldo zerado (0.0 SOL) | Positivo / Regra de Negócio |
| **CT007** | Acionar abertura do endereço auditado no Solana Explorer | Positivo / Integração SO |
| **CT008** | Tratar falha de conectividade ou indisponibilidade dos nós RPC da Solana | Negativo / Resiliência |

---

## 3. Especificação dos Casos de Teste

---

### **CT001 - Validar estado inicial e componentes da interface gráfica**

#### **Objetivo**
Garantir que a aplicação inicializa com todos os componentes visuais, textos instrucionais e estados de botões em conformidade com as especificações visuais e funcionais.

#### **Pré-Condições**
- Aplicação **Auditor Solana** instalada e compilada.
- Java Runtime Environment (JRE/JDK 21+) configurado.

#### **Passos**

| **Id** | **Ação** | **Resultado Esperado** |
| :--- | :--- | :--- |
| 1 | Iniciar a aplicação executando o arquivo `executar.bat` ou `AuditorSolana.jar`. | A janela gráfica abre no centro da tela com o título `"Auditor de Contas Solana Devnet"` e dimensões de aproximadamente 620x420 pixels. |
| 2 | Observar os elementos visuais do painel superior. | Exibe o rótulo `"Digite ou cole o endereço da conta (Devnet):"`, um campo de texto vazio com borda roxa e o botão `"Auditar Conta"` com fundo preto e texto branco. |
| 3 | Observar a área central de resultados. | Exibe uma área de texto com fundo branco, borda roxa, fonte monoespaçada e o texto inicial:<br>`================ RELATÓRIO ================`<br><br>`>>> Digite a chave pública acima e clique em 'Auditar Conta'.` |
| 4 | Tentar editar o conteúdo da área central de resultados digitando no teclado. | O campo não permite edição (propriedade `setEditable(false)` ativa). |
| 5 | Observar o botão inferior `"Abrir no Solana Explorer"`. | O botão é visível na parte inferior, porém está **desabilitado** (`setEnabled(false)`). |

#### **Resultados Esperados**
- A interface é renderizada sem distorções, com paleta de cores preta, branca e roxa aplicada.
- O botão `"Auditar Conta"` está habilitado e o botão `"Abrir no Solana Explorer"` está desabilitado.

#### **Critérios de Aceitação**
- Nenhum componente visual sobreposto ou cortado.
- Impossibilidade de edição do relatório pelo usuário.
- O botão de abertura no navegador deve permanecer inativo até que uma auditoria válida seja concluída.

---

### **CT002 - Bloquear consulta com campo de endereço vazio ou contendo apenas espaços**

#### **Objetivo**
Validar que o sistema impede a tentativa de consulta à rede Solana Devnet quando o campo de endereço estiver vazio ou preenchido exclusivamente com espaços em branco.

#### **Pré-Condições**
- Aplicação aberta no estado inicial.
- Botão **Auditar Conta** habilitado.

#### **Passos**

| **Id** | **Ação** | **Resultado Esperado** |
| :--- | :--- | :--- |
| 1 | Deixar o campo de endereço totalmente em branco. | O cursor fica posicionado no campo sem caracteres. |
| 2 | Clicar no botão **Auditar Conta**. | Uma janela modal de aviso (`JOptionPane`) é apresentada com a mensagem: `"Por favor, digite um endereço."`. |
| 3 | Clicar no botão **OK** da janela modal de aviso. | A janela de diálogo fecha e o foco retorna à aplicação principal. |
| 4 | Inserir múltiplos espaços em branco no campo (ex: `"     "`). | O campo aceita os espaços. |
| 5 | Clicar novamente no botão **Auditar Conta**. | O sistema aplica o método `trim()`, detecta o campo como vazio e reapresenta o diálogo: `"Por favor, digite um endereço."`. |

#### **Resultados Esperados**
- Nenhuma requisição RPC externa é disparada para a rede Solana.
- A área de relatório mantém o texto anterior sem alterações.
- O botão **Abrir no Solana Explorer** permanece desabilitado.

#### **Critérios de Aceitação**
- Diálogo modal exibido com a mensagem exata `"Por favor, digite um endereço."`.
- Nenhuma exceção técnica é disparada no console/log.
- O botão **Abrir no Solana Explorer** permanece inativo.

---

### **CT003 - Rejeitar consulta com chave pública Base58 inválida**

#### **Objetivo**
Validar que a aplicação rejeita qualquer valor que não atenda à especificação de chave pública da Solana (alfabeto Base58 de 32 bytes decodificados), informando erro claro ao usuário.

#### **Pré-Condições**
- Aplicação aberta e conectada à internet.

#### **Passos**

| **Id** | **Ação** | **Resultado Esperado** |
| :--- | :--- | :--- |
| 1 | Inserir uma sequência com caracteres proibidos no padrão Base58 (ex: contendo `0`, `O`, `I`, `l` ou símbolos: `chaveInvalida001!@#`). | O texto é aceito no campo de entrada. |
| 2 | Clicar no botão **Auditar Conta**. | O botão é temporariamente desabilitado e a consulta é processada em segundo plano. |
| 3 | Observar a resposta gerada na área de relatório. | A área de texto é preenchida com o relatório de erro formatado:<br>`================ ERRO ================`<br><br>`O endereço digitado não é uma chave Base58 válida da Solana.` |
| 4 | Inserir uma chave muito curta (ex: `"ABC123"`) e clicar em **Auditar Conta**. | O sistema apresenta exatamente o mesmo relatório de erro de chave Base58 inválida. |

#### **Resultados Esperados**
- A exceção `IllegalArgumentException` é capturada e tratada graciosamente pela aplicação.
- O botão **Auditar Conta** volta a ficar habilitado para nova tentativa.
- O botão **Abrir no Solana Explorer** permanece desabilitado.

#### **Critérios de Aceitação**
- A mensagem de erro exibida deve ser exatamente: `"O endereço digitado não é uma chave Base58 válida da Solana."`.
- A aplicação não deve fechar, travar ou congelar.

---

### **CT004 - Validar bloqueio de clique duplo e responsividade da UI durante o carregamento**

#### **Objetivo**
Verificar se o sistema protege contra requisições concorrentes (clique duplo acidental) e mantém a interface gráfica responsiva enquanto comunica-se com a rede da Solana.

#### **Pré-Condições**
- Aplicação em execução.
- Endereço válido da Solana Devnet disponível (ex: `Vote111111111111111111111111111111111111111`).

#### **Passos**

| **Id** | **Ação** | **Resultado Esperado** |
| :--- | :--- | :--- |
| 1 | Inserir o endereço válido no campo de texto. | O endereço é exibido no campo. |
| 2 | Clicar no botão **Auditar Conta** e tentar clicar repetidamente no botão imediatamente após o primeiro clique. | No primeiro clique, o botão **Auditar Conta** tem seu estado alterado para desabilitado (`setEnabled(false)`), impedindo novos cliques. |
| 3 | Observar a área de relatório logo após o clique. | Exibe a mensagem de progresso: `"Consultando nós validadores da Solana Devnet...\n\n"`. |
| 4 | Durante a consulta, tentar mover a janela, redimensionar ou rolar a tela. | A interface gráfica continua respondendo aos eventos do sistema operacional sem congelamento (devido ao uso de thread secundária). |
| 5 | Aguardar o término do processamento. | O botão **Auditar Conta** é automaticamente reabilitado. |

#### **Resultados Esperados**
- Apenas uma requisição RPC é despachada aos nós validadores.
- O usuário recebe feedback imediato de que a consulta está em andamento.
- A janela principal nunca entra em estado de "Não Respondendo" no Windows.

#### **Critérios de Aceitação**
- O botão **Auditar Conta** permanece inativo durante todo o período da chamada assíncrona.
- A interface gráfica mantém taxa de resposta imediata para manipulação da janela.

---

### **CT005 - Consultar com sucesso conta válida com saldo positivo na Devnet**

#### **Objetivo**
Validar o fluxo completo de auditoria para uma conta ativa e existente na rede Solana Devnet, conferindo a recuperação do bloco/slot, a conversão monetária de Lamports para SOL e a exibição do relatório formatado.

#### **Pré-Condições**
- Aplicação em execução com acesso irrestrito à internet.
- Chave pública Devnet conhecida com saldo positivo (ex: conta de testes oficial ou faucet Devnet).

#### **Passos**

| **Id** | **Ação** | **Resultado Esperado** |
| :--- | :--- | :--- |
| 1 | Inserir a chave pública válida com saldo no campo de texto (ex: `4ND1mBQtrMJVYVfKf2PJy9NZUZdTA355FkUepV5d7yC3`). | Chave preenchida no campo. |
| 2 | Clicar no botão **Auditar Conta**. | Botão desabilita e mensagem de consulta aos validadores é exibida. |
| 3 | Aguardar a resposta dos nós da Solana Devnet. | O relatório final é montado e exibido na área de texto. |
| 4 | Validar os campos do relatório gerado. | O relatório deve conter:<br>1. `"================ RELATÓRIO ================"`<br>2. `"Endereço:  <chave_digitada>"`<br>3. `"Bloco/Slot: <numero_positivo>"`<br>4. `"Saldo Real: <valor> SOL"`<br>5. `"Status: Conta auditada diretamente no livro-razão!"` |
| 5 | Conferir a conversão do saldo em SOL. | O valor em SOL deve corresponder exatamente a: $\text{Lamports} \div 1.000.000.000,0$. |
| 6 | Verificar o estado dos botões após a exibição do relatório. | O botão **Auditar Conta** é reabilitado e o botão **Abrir no Solana Explorer** torna-se **habilitado**. |

#### **Resultados Esperados**
- Consulta finalizada com sucesso e dados extraídos diretamente do livro-razão descentralizado.
- O botão de abertura no explorador externo é liberado para o usuário.

#### **Critérios de Aceitação**
- O bloco/slot retornado deve ser um número inteiro longo maior que zero.
- O saldo exibido deve ter unidade `"SOL"` e refletir a divisão por 1 bilhão.
- O botão **Abrir no Solana Explorer** deve estar ativo (`enabled == true`).

---

### **CT006 - Consultar com sucesso conta válida com saldo zerado (0.0 SOL)**

#### **Objetivo**
Garantir que contas válidas recém-geradas (que nunca receberam airdrop/transferência ou com saldo esgotado) sejam auditadas com sucesso, exibindo saldo `0.0 SOL` sem falhas de conversão ou exceções.

#### **Pré-Condições**
- Chave pública Solana válida recém-gerada sem transações registradas.

#### **Passos**

| **Id** | **Ação** | **Resultado Esperado** |
| :--- | :--- | :--- |
| 1 | Inserir a chave pública válida de saldo zero no campo de endereço. | Chave exibida no campo. |
| 2 | Clicar no botão **Auditar Conta**. | O sistema executa a consulta RPC aos nós da Devnet. |
| 3 | Observar a linha do saldo no relatório gerado. | O campo de saldo deve exibir expressamente: `"Saldo Real: 0.0 SOL"`. |
| 4 | Observar a linha do Bloco/Slot. | Deve exibir o slot atual da rede normalmente. |
| 5 | Observar o status final da auditoria. | Exibe `"Status: Conta auditada diretamente no livro-razão!"`. |

#### **Resultados Esperados**
- O sistema não trata saldo zero como erro ou conta inexistente.
- A conversão aritmética $0 \div 1.000.000.000$ resulta em `0.0` sem falhas numéricas.

#### **Critérios de Aceitação**
- O relatório exibe com exatidão `"Saldo Real: 0.0 SOL"`.
- O botão **Abrir no Solana Explorer** é habilitado.

---

### **CT007 - Acionar abertura do endereço auditado no Solana Explorer**

#### **Objetivo**
Validar a funcionalidade de integração com o sistema operacional para abertura do explorador público da Solana no navegador padrão, com a URL parametrizada para o cluster Devnet.

#### **Pré-Condições**
- Realizar previamente uma consulta válida com sucesso (CT005 ou CT006), de modo que o botão **Abrir no Solana Explorer** esteja habilitado.
- Navegador de internet padrão instalado e configurado no sistema operacional (Chrome, Edge, Firefox, etc.).

#### **Passos**

| **Id** | **Ação** | **Resultado Esperado** |
| :--- | :--- | :--- |
| 1 | Verificar que o botão **Abrir no Solana Explorer** está habilitado. | Botão com borda roxa e clicável. |
| 2 | Clicar no botão **Abrir no Solana Explorer**. | A aplicação aciona a API `java.awt.Desktop.browse(URI)`. |
| 3 | Observar o comportamento do sistema operacional. | Uma nova aba ou janela do navegador padrão é aberta automaticamente. |
| 4 | Validar a URL carregada no navegador. | A URL deve seguir rigorosamente a estrutura:<br>`https://explorer.solana.com/address/<endereco_digitado>?cluster=devnet` |
| 5 | Conferir as informações exibidas na página web do Solana Explorer. | O explorador oficial da Solana deve exibir a página de detalhes da conta na rede Devnet, correspondendo ao endereço auditado na aplicação desktop. |

#### **Resultados Esperados**
- O link web é montado corretamente com o parâmetro `?cluster=devnet`.
- A aplicação desktop permanece ativa e sem travamentos após a abertura do navegador.

#### **Critérios de Aceitação**
- O navegador padrão é disparado exibindo a URL exata do endereço auditado.
- Se houver falha de SO ao abrir o navegador, a mensagem modal `"Erro ao abrir link: ..."` é exibida.

---

### **CT008 - Tratar falha de conectividade ou indisponibilidade dos nós RPC da Solana**

#### **Objetivo**
Validar o tratamento de falhas em situações de ausência de conexão com a internet, bloqueio de firewall ou indisponibilidade temporária dos nós validadores públicos da Solana Devnet (`https://api.devnet.solana.com`).

#### **Pré-Condições**
- Aplicação aberta em ambiente com rede desconectada (modo avião ativado ou cabo de rede desconectado) ou com bloqueio de saída para a porta 443 do endpoint da Solana.
- Endereço Solana válido inserido no campo de texto.

#### **Passos**

| **Id** | **Ação** | **Resultado Esperado** |
| :--- | :--- | :--- |
| 1 | Desconectar o computador da internet (ou desativar a placa de rede). | Conexão de rede inativa. |
| 2 | Inserir uma chave pública Solana válida no campo de texto. | Chave preenchida. |
| 3 | Clicar no botão **Auditar Conta**. | O botão desabilita e a mensagem `"Consultando nós validadores da Solana Devnet...\n\n"` é exibida. |
| 4 | Aguardar o tempo limite de conexão (*timeout*) da biblioteca HTTP. | A requisição falha e a exceção genérica é interceptada no bloco `catch (Exception ex)`. |
| 5 | Observar a mensagem de erro na área de relatório. | O relatório exibe o formato estruturado de falha de conexão:<br>`================ ERRO ================"`<br><br>`Não foi possível auditar.`<br><br>`Verifique sua conexão ou o endereço.`<br><br>`Detalhe: <mensagem_tecnica_da_excecao>` |
| 6 | Verificar o estado dos botões após a exibição do erro. | O botão **Auditar Conta** volta a ficar habilitado. O botão **Abrir no Solana Explorer** permanece desabilitado. |

#### **Resultados Esperados**
- A aplicação não fecha inesperadamente nem congela durante o timeout de rede.
- O usuário é orientado claramente a checar sua conexão ou o endereço.

#### **Critérios de Aceitação**
- Exibição visível das mensagens `"Não foi possível auditar."` e `"Verifique sua conexão ou o endereço."`.
- Reativação do botão **Auditar Conta** permitindo novas tentativas assim que a conexão for restabelecida.

---

## 4. Recomendações de Qualidade e Boas Práticas

1. **Evitar Dessincronização do Botão Explorer:**
   - *Observação:* Se o usuário alterar o texto no campo após uma consulta bem-sucedida sem clicar novamente em "Auditar Conta", o botão "Abrir no Solana Explorer" usará o novo texto digitado. Recomenda-se armazenar a última chave auditada com sucesso em uma variável de controle para compor a URL do Explorer.
2. **Formatação Numérica (DecimalFormat):**
   - *Observação:* Valores fracionários muito pequenos podem ser exibidos em notação científica pelo tipo `double` padrão do Java. Recomenda-se o uso de `DecimalFormat("0.#########")` ou `BigDecimal` para assegurar apresentação legível em relatórios de auditoria.
3. **Seleção de Nós Alternativos (RPC Fallback):**
   - *Observação:* O endpoint público oficial da Solana Devnet possui limitações de taxa de requisições (*rate limiting*). Testes frequentes em sequência podem acarretar em respostas HTTP 429 (Too Many Requests), acionando o cenário CT008.
