# Documento de Casos de Testes - Sistema Auditor Solana

**Objetivo:** Criar o documento de Casos de Testes funcionais para o sistema **Auditor Solana**, uma aplicação desktop desenvolvida em **Java (Swing)** para consulta pública de contas e saldos na rede **Solana Devnet**.

Atue como um **Analista de Qualidade Sênior**, analise o código-fonte (incluindo a classe `org.example.DemoSolana`) e a documentação do projeto na pasta `Docs`, e defina os cenários de teste manuais necessários para validar todos os fluxos, regras de negócio e estados da interface.

**Instruções específicas:**

- **Fidelidade ao projeto:** Baseie-se estritamente no código-fonte e na documentação existente. Não invente telas, funcionalidades de login, envio de transações, troca de rede (Mainnet) ou recursos que não estejam implementados no sistema atual.
- **Cobertura esperada:** Cubra o estado inicial da interface, validação de campo vazio/espaços, validação de chave pública Base58 inválida, comportamento durante o carregamento (bloqueio de clique duplo e responsividade da UI), consulta de conta válida com saldo e sem saldo, conversão de Lamports para SOL, abertura do link no Solana Explorer e tratamento de falhas de conexão/rede RPC.
- **Exclusões:** Não avalie performance nem crie scripts de automação; o foco é exclusivamente em testes manuais funcionais.
- **Formato e destino:** Escreva a documentação em **Markdown** e salve o arquivo na pasta **Docs** do projeto (por exemplo, `Docs/casos-de-teste.md`).
- **Padrão de Teste:** Siga exatamente o modelo estruturado abaixo, mantendo passos objetivos e critérios de aceitação verificáveis.

---

## Modelo de Caso de Teste

### **CT00X - [Nome do Caso de Teste]**

#### **Objetivo**
Descreva claramente o que está sendo validado neste cenário.

#### **Pré-Condições**
Liste o estado necessário antes de iniciar o teste (aplicação desktop em execução, acesso à internet para o endpoint `https://api.devnet.solana.com`, endereço de teste disponível, navegador padrão configurado, etc.).

#### **Passos**

| **Id** | **Ação** | **Resultado Esperado** |
| :--- | :--- | :--- |
| 1 | Ação objetiva do usuário | Comportamento esperado na interface |

#### **Resultados Esperados**
Descreva o estado final esperado do sistema após a conclusão dos passos (habilitação de botões, mensagens exibidas, valores convertidos ou abertura de link externo).

#### **Critérios de Aceitação**
Liste condições objetivas e verificáveis que comprovam a aprovação do caso de teste.

---

## Exemplo de Caso de Teste

### **CT001 - Bloquear consulta com campo de endereço vazio**

#### **Objetivo**
Validar que o sistema impede a consulta à rede Solana Devnet quando o campo de endereço está vazio ou contém apenas espaços em branco.

#### **Pré-Condições**
- A aplicação desktop **Auditor Solana** está aberta e no estado inicial.
- O botão **Auditar Conta** está habilitado e o botão **Abrir no Solana Explorer** está desabilitado.

#### **Passos**

| **Id** | **Ação** | **Resultado Esperado** |
| :--- | :--- | :--- |
| 1 | Manter o campo de endereço vazio (ou inserir apenas espaços em branco). | O campo aceita a entrada sem travamentos. |
| 2 | Clicar no botão **Auditar Conta**. | O sistema interrompe a operação imediatamente, sem disparar requisição RPC para a Devnet. |
| 3 | Observar a mensagem exibida na interface e o estado dos botões. | É exibido o alerta `"Por favor, digite um endereço."`, o botão **Auditar Conta** permanece ativo e o botão **Abrir no Solana Explorer** continua desabilitado. |

#### **Resultados Esperados**
- Nenhuma requisição externa é enviada aos nós validadores da Solana Devnet.
- O usuário recebe feedback claro solicitando o preenchimento do endereço.

#### **Critérios de Aceitação**
- A mensagem `"Por favor, digite um endereço."` é exibida de forma visível na interface.
- O botão **Abrir no Solana Explorer** permanece desabilitado após a tentativa inválida.
- A aplicação não apresenta exceções não tratadas ou travamentos.

---

## Diretrizes Finais
1. Inclua cenários positivos, negativos e de estado de interface (carregamento, sucesso e erro).
2. Use as mensagens exatas da aplicação sempre que identificáveis no código ou na documentação.
3. Evite passos genéricos ou ambíguos para que qualquer QA ou desenvolvedor consiga executar os testes sem dúvidas.

---
