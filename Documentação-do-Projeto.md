# Documentação do Projeto

Esta seção centraliza a documentação conceitual e técnica do projeto MEI2ME.

## 1. Visão Geral e Escopo

-   **Descrição**: O MEI2ME é uma plataforma digital para facilitar a transição do regime de Microempreendedor Individual (MEI) para Microempresa (ME), auxiliando o empreendedor durante o processo e reduzindo a complexidade burocrática.
-   **Objetivo Geral**: Desenvolver uma plataforma digital utilizando Node.js, React.js, PostgreSQL, OCR e IA para simplificar a transição MEI-ME.
-   **Público-Alvo**: Microempreendedores Individuais (MEIs) no Brasil que estão próximos do limite de faturamento ou que precisam/desejam migrar para Microempresa (ME).
-   **Escopo do MVP**: O sistema foca em auxiliar o MEI nos processos autônomos da transição, oferecendo orientação e direcionamento quando a intervenção de contadores ou órgãos governamentais é necessária. As únicas integrações externas previstas no MVP são via APIs para Chatbot (IA) e OCR.
    -   [[Link para o Documento do MVP Final]] *(Referenciar `mvp_final_tcc.md`)*

## 2. Requisitos

-   **Requisitos Funcionais e Não Funcionais Detalhados**: Descrição completa de cada funcionalidade do MVP, fluxos, parâmetros e critérios.
    -   [[Link para Detalhamento das Funcionalidades do MVP]] *(Referenciar `detalhamento_funcionalidades_mvp.md`)*
-   **Requisitos Validados e Proposta de MVP**: Tabela consolidada dos requisitos selecionados para o MVP.
    -   [[Link para Requisitos Validados e Proposta de MVP]] *(Referenciar `requisitos_validados_e_proposta_mvp.md`)*
-   **Requisitos Mínimos de Sistema**: Especificações de hardware, software e infraestrutura para desenvolvimento e execução.
    -   [[Link para Requisitos Mínimos Detalhados]] *(Referenciar `requisitos_minimos_mei2me_detalhados.md`)*
    -   [[Link para Referências dos Requisitos Mínimos]] *(Referenciar `referencias_requisitos_minimos.md`)*

## 3. Arquitetura do Sistema

-   **Visão Geral**: A arquitetura segue um modelo de aplicação web moderna, separando claramente as responsabilidades entre frontend, backend e banco de dados, orquestrados via Docker.
    -   **Frontend**: React.js com TypeScript, utilizando Tailwind CSS e ShadCN UI para componentização e estilização.
    -   **Backend**: API RESTful desenvolvida com NestJS (Node.js) e TypeScript, seguindo princípios de arquitetura modular.
    -   **Banco de Dados**: PostgreSQL, gerenciado via TypeORM (ou Prisma).
    -   **Infraestrutura**: Docker e Docker Compose para ambientes de desenvolvimento e produção (deploy em Vercel/Render/Railway).
-   **Diagrama de Arquitetura**: *(Incorporar aqui um diagrama visual da arquitetura)*
    ```mermaid
    graph TD
        A[Usuário (Navegador)] --> B(Frontend - React);
        B --> C{API Backend - NestJS};
        C --> D[Banco de Dados - PostgreSQL];
        C --> E{API Externa - IA Chatbot};
        C --> F{API Externa - OCR (Futuro)};
    ```
-   **Justificativas Tecnológicas**: Ver seção 9.9 do [[Documento Completo do TCC]].

## 4. Modelo de Dados

-   **Diagrama Entidade-Relacionamento (DER)**: *(Incorporar aqui o DER do banco de dados)*
-   **Descrição das Entidades Principais**:
    -   `User`: Informações de autenticação e perfil do usuário.
    -   `BusinessProfile`: Dados do MEI/ME (CNPJ, faturamento, CNAEs, etc.).
    -   `TransitionStep`: Etapas do processo de transição.
    -   `Document`: Informações sobre documentos necessários e status.
    -   `ChecklistItem`: Itens do checklist personalizado.
    -   *(Adicionar outras entidades conforme modelo)*
-   **Scripts de Migração**: Localizados em `backend/src/database/migrations/` (*confirmar caminho*).

## 5. Documentação da API Backend

-   **Endpoint Base**: `http://localhost:5000/api` (*confirmar*)
-   **Autenticação**: JWT (Bearer Token)
-   **Documentação Interativa (Swagger/OpenAPI)**: Link para a documentação gerada automaticamente pelo NestJS (ex: `http://localhost:5000/api-docs`).
-   **Principais Endpoints**:
    -   `POST /auth/login`: Autenticação do usuário.
    -   `POST /auth/register`: Cadastro de novo usuário.
    -   `GET /profile`: Obter perfil do usuário logado.
    -   `POST /diagnosis`: Submeter dados do diagnóstico inicial.
    -   `GET /checklist`: Obter checklist personalizado.
    -   *(Listar outros endpoints relevantes)*

## 6. Design e UI/UX

-   **Protótipos**: [Link para o Figma com os protótipos de baixa e alta fidelidade]
-   **Guia de Estilo**:
    -   **Cores**: Paleta principal (Azuis, Verdes), cores secundárias e de status.
    -   **Tipografia**: Fontes utilizadas para títulos e corpo de texto.
    -   **Componentes**: Biblioteca ShadCN UI. [[Link para Documentação ShadCN UI]](https://ui.shadcn.com/docs)
    -   **Layout**: Grid, espaçamentos e responsividade.
-   **Personas**: Baseado no documento [[Persona MEI-ME - Estratégia e Posicionamento.pdf]].

*(Nota: Substitua os placeholders `[[Link para ...]]` pelos links reais para as outras páginas da Wiki ou documentos externos/internos ao repositório.)*

![Work in Progress](https://png.pngtree.com/png-vector/20220616/ourmid/pngtree-work-in-progress-warning-sign-with-yellow-and-black-stripes-painted-png-image_5060340.png)