# MVP - MEI2ME

Este documento registra a definição do MVP (Produto Mínimo Viável) para o sistema "Assistente Facilitador para Transição MEI-ME", conforme estipulado em 19/05/2025.

O sistema tem como objetivo auxiliar o MEI em todos os processos que podem ser feitos de maneira autônoma para realizar a transição para ME. A partir do momento em que algum processo exija por lei que seja feito com auxílio de um contador ou entidade governamental, o sistema irá apenas orientar o MEI.

As únicas integrações com sistemas externos serão realizadas via APIs, visando o funcionamento do ChatBot de IA e do OCR para processamento de documentos.

## Sumário

## **Requisitos Funcionais do MVP**

|ID  |Módulo                                           |Descrição                                                                                                                  |
|----|-------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
|RF01|Onboarding                                       |O sistema deve fornecer uma página inicial com explicação sobre o funcionamento do software, seus objetivos e público-alvo.|
|RF05|Login e Acesso                                   |O sistema deve fornecer autenticação por (e-mail, celular, CPF ou CNPJ) e senha.                                           |
|RF06|Login e Acesso                                   |O sistema deve permitir recuperação de senha por e-mail.                                                                   |
|RF11|Diagnóstico Inicial                              |O sistema deve permitir que o usuário informe dados relevantes (faturamento, atividades exercidas, etc.).                  |
|RF12|Diagnóstico Inicial                              |O sistema deve verificar, com base nas informações fornecidas pelo usuário, se ele atende aos critérios para transição.    |
|RF13|Diagnóstico Inicial                              |O sistema deve informar o resultado e os critérios legais de migração utilizados na análise com base nas respostas.        |
|RF14|Diagnóstico Inicial                              |O sistema deve informar os riscos caso o MEI continue nessa categoria mesmo estando elegível à migração.                   |
|RF19|Checklist Inteligente de Documentos              |O sistema deve gerar um checklist adaptado ao perfil do usuário.                                                           |
|RF20|Checklist Inteligente de Documentos              |O sistema deve explicar por que cada documento é necessário, como obtê-lo e oferecer modelo para download.                 |
|RF25|Passo a Passo - Geração Guiada do Contrato Social|O sistema deve oferecer um editor interativo de contrato social com formulário dividido em seções.                         |
|RF28|Passo a Passo - Geração Guiada do Contrato Social|O sistema deve permitir exportação do contrato social em múltiplos formatos (PDF, DOCX).                                   |
|RF29|Passo a Passo - Registro na Junta Comercial      |O sistema deve fornecer instruções personalizadas por estado para registro na Junta Comercial.                             |
|RF34|Passo a Passo - Atualização do CNPJ              |O sistema deve fornecer instruções detalhadas para preenchimento do DBE (Documento Básico de Entrada).                     |
|RF35|Passo a Passo - Atualização do CNPJ              |O sistema deve fornecer checklist de possíveis pendências fiscais que podem impedir a atualização do CNPJ.                 |
|RF37|Passo a Passo - Atualização do CNPJ              |O sistema deve fornecer orientação para obtenção do CNPJ atualizado.                                                       |
|RF42|Passo a Passo - Alteração do Regime Tributário   |O sistema deve apresentar comparativo de regimes tributários disponíveis.                                                  |
|RF43|Passo a Passo - Alteração do Regime Tributário   |O sistema deve fornecer instruções para opção pelo Simples Nacional.                                                       |
|RF44|Passo a Passo - Alteração do Regime Tributário   |O sistema deve apresentar calendário de prazos críticos para alteração tributária.                                         |
|RF46|Passo a Passo - Obrigações Fiscais e Contábeis   |O sistema deve apresentar calendário fiscal com as principais obrigações da ME.                                            |
|RF48|Passo a Passo - Obrigações Fiscais e Contábeis   |O sistema deve orientar sobre a contratação de contador.                                                                   |
|RF51|Simulador Financeiro                             |O sistema deve calcular e comparar a carga tributária entre MEI e ME com base em dados fornecidos pelo usuário.            |
|RF55|Assistente Virtual (Chatbot)                     |O sistema deve responder a perguntas frequentes sobre a transição MEI-ME.                                                  |
|RF57|Assistente Virtual (Chatbot)                     |O sistema deve explicar termos técnicos em linguagem simples.                                                              |
|RF59|Dashboard de Acompanhamento                      |O sistema deve apresentar visão geral do progresso da transição.                                                           |

## **Requisitos Não Funcionais do MVP**

|ID   |Categoria       |Descrição                                                                                       |
|-----|----------------|------------------------------------------------------------------------------------------------|
|RNF01|Usabilidade     |O sistema deve ter interface responsiva, adaptando-se a diferentes tamanhos de tela.            |
|RNF04|Desempenho      |O tempo de resposta das funções não deve exceder 2 segundos.                                    |
|RNF02|Usabilidade     |O sistema deve utilizar linguagem simples e acessível, evitando jargões técnicos sem explicação.|
|RNF09|Confiabilidade  |A precisão do OCR para processamento de documentos deve ser superior a 90%.                     |
|RNF06|Segurança       |O sistema deve criptografar dados sensíveis em conformidade com a LGPD.                         |
|RNF10|Confiabilidade  |A acurácia das respostas do chatbot deve ser superior a 85%.                                    |
|RNF12|Manutenibilidade|O sistema deve seguir uma arquitetura modular para facilitar atualizações.                      |
|RNF16|Conformidade    |O sistema deve estar em conformidade com a LGPD.                                                |
|RNF13|Manutenibilidade|O código deve seguir padrões de desenvolvimento e documentação.                                 |
|RNF14|Portabilidade   |O sistema deve funcionar nos principais navegadores (Chrome, Firefox, Safari, Edge).            |

> Este documento serve como referência oficial para o escopo do MVP e deve orientar todas as decisões de desenvolvimento até a entrega da primeira versão do sistema.
>