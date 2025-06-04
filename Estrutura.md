# Anatomia MEI2ME

## Front-end


<img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-client.svg" width="50" height="50">

- **client/**
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-node.svg" width="50" height="50">
    
    - **node_modules/**
        - Pasta onde o `npm` ou `pnpm` instala todas as dependências declaradas no `package.json`.
        - **Você nunca precisa (nem deve) mexer manualmente nela.**
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-public.svg" width="50" height="50">
    
    - **public/**
        - Contém arquivos **estáticos** que serão servidos como estão.
        - Ex: imagens, ícones, `robots.txt`, `favicon.ico`.
        
        > ⚠️ Qualquer coisa colocada aqui não passa pelo build do Vite.
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-src.svg" width="50" height="50">
    
    - **src/**
        - Aqui vai o **código-fonte principal** do frontend (componentes, rotas, serviços, etc).
        - Essa é a pasta que mais vamos detalhar depois.
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/git.svg" width="50" height="50">
    
    - **.gitignore**
        - Arquivo que **diz ao Git o que ignorar**.
        - Ex: `node_modules`, arquivos de build, `.env`.
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/json.svg" width="50" height="50">
    
    - **components.json**
        - Gerado pelo **Shadcn/UI**.
        - Armazena os componentes instalados do Shadcn (`npx shadcn-ui@latest init`).
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/eslint.svg" width="50" height="50">
    
    - **eslint.config.js**
        - Arquivo de configuração do **ESLint**, usado para garantir **qualidade de código**.
        - Define regras, plugins e ambientes válidos (React, TS, etc.).
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/html.svg" width="50" height="50">
    
    - **index.html**
        - Arquivo base da aplicação. O Vite injeta o bundle final aqui.
        - Contém a `div#root` onde o React vai "montar" a aplicação.
        - É o ponto de entrada do HTML na build final.
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/nodejs.svg" width="50" height="50">
    
    - **package.json** e **package-lock.json**
        - `package.json`: define dependências, scripts e metadados do projeto.
        - `package-lock.json`: **trava versões exatas** das libs instaladas.
        
        > ⚠️ Nunca edite o package-lock.json na mão.
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/readme.svg" width="50" height="50">
    
    - **README.md**
        - Explicações e instruções sobre como rodar ou contribuir com o projeto frontend.
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/tsconfig.svg" width="50" height="50">
    
    - **tsconfig.app.json**
        - Específico para o app (Vite/React).
        - Costuma incluir apenas os arquivos do `src/`, excluindo testes ou arquivos de build.
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/tsconfig.svg" width="50" height="50">
    
    - **tsconfig.json**
        - Configuração principal do **TypeScript**. Pode incluir ou estender outros arquivos.
        - Define caminhos, alvo de build (`ES2020`, `ESNext`, etc).
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/tsconfig.svg" width="50" height="50">
    
    - **tsconfig.node.json**
        - Focado no ambiente Node.js.
        - Útil para scripts auxiliares ou paracompilar coisas específicas do Node (ex: scripts CLI).
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/vite.svg" width="50" height="50">
    
    - **vite.config.ts**
        - Arquivo de configuração do **Vite**.
        - Define plugins (como `@vitejs/plugin-react`), paths, proxies, etc.
        
    
    | Arquivo/pasta | Função principal |
    | --- | --- |
    | `public/` | Arquivos estáticos |
    | `src/` | Código-fonte da aplicação |
    | `vite.config.ts` | Configuração do bundler |
    | `index.html` | Entrada da aplicação HTML |
    | `tsconfig*.json` | Configuração do TypeScript |
    | `eslint.config.js` | Regras de linting |
    | `components.json` | Registro do Shadcn UI |
    | `package.json` | Scripts, dependências, e metadados |
    | `README.md` | Guia para desenvolvedores |

<img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-src.svg" width="50" height="50">

- **src/**
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-resource.svg" width="50" height="50">
    
    - **assets/**
        - Armazena **imagens, ícones, SVGs ou vídeos** utilizados na UI.
        - O `react.svg` vem como placeholder no template Vite.
        
        > ✅ Está sendo usado da forma correta — podemos adicionar logos, imagens e outros recursos estáticos aqui.
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-components.svg" width="50" height="50">
    
    - **components/**
        - Onde você armazena os **componentes reutilizáveis** da sua interface.
        - A subpasta `ui/` indica que estamos usando uma **arquitetura baseada em design system**.
        
        <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-ui.svg" width="50" height="50">
        
        - **ui/button.tsx**
            - Um botão estilizado com **TailwindCSS** e baseado no **Shadcn UI**.
            - Pode conter variantes (ex: primário, secundário), ícones e props customizadas.
            
            > ✅ Essa separação em components/ui/ é uma prática recomendada em projetos organizados.
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-hook.svg" width="50" height="50">
    
    - **hooks/**
        
        👉 Guarda **hooks personalizados reutilizáveis**.
        
        Exemplos:
        
        ```
        useAuth.ts       // Verifica autenticação e retorno de usuário
        useDebounce.ts   // Delay em valores (útil em pesquisas)
        useMediaQuery.ts // Detecta largura da tela
        ```
        
        > 🔁 Reutilizável, testável, e separado da UI.
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-lib.svg" width="50" height="50">
    
    - **lib/**
        - Guarda **funções utilitárias** ou **helpers** que não pertencem a um componente visual específico.
        
        <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/typescript.svg" width="50" height="50">
        
        - **utils.ts**
            - Pode conter funções como `cn()` (classNames), formatação de data, máscaras, etc.
            
            > ✅ Separar utilitários dessa forma ajuda a manter o código limpo e reutilizável.

    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-views.svg" width="50" height="50">
    
    - **pages/**
        
        👉 Contém **módulos funcionais** ou **telas completas** da aplicação.
        
        - Ex: `dashboard/`, `onboard/`, `login/`
        - Cada pasta pode conter:
            - `Page.tsx` (componente principal da tela)
            - `components/` internos (específicos daquela feature)
            - `forms/`, `schema.ts`, etc
        
        > 🧠 Facilita o isolamento por domínio, seguindo o princípio de coesão.
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-routes.svg" width="50" height="50">
    
    - **routes/**
        
        👉 Centraliza as **rotas da aplicação** usando React Router (ou outro sistema).
        
        Exemplo de `routes/index.tsx`:
        
        ```tsx
        import { BrowserRouter, Routes, Route } from "react-router-dom";
        import Dashboard from "@/features/dashboard/DashboardPage";
        
        export function AppRoutes() {
          return (
            <BrowserRouter>
              <Routes>
                <Route path="/" element={<Dashboard />} />
              </Routes>
            </BrowserRouter>
          );
        }
        ```
        
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-controller.svg" width="50" height="50">
    
    - **services/**
        
        👉 Organiza chamadas à **API externa ou interna**.
        
        Exemplo:
        
        ```tsx
        // services/api.ts
        export const api = axios.create({
          baseURL: import.meta.env.VITE_API_URL,
        });
        
        // services/userService.ts
        export async function getUser() {
          return api.get("/users/me");
        }
        ```
        
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-store.svg" width="50" height="50">
    
    - **store/**
        
        👉 Guarda o **estado global** com Zustand, Redux, Context API etc.
        
        Exemplo com Zustand:
        
        ```tsx
        // store/useUserStore.ts
        import { create } from 'zustand';
        
        export const useUserStore = create((set) => ({
          user: null,
          setUser: (user) => set({ user }),
        }));
        
        ```
        
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-css.svg" width="50" height="50">
    
    - **styles/**
        
        👉 Guarda **variáveis globais**, como `tokens.css`, `tailwind.config`, ou utilitários CSS.
        
        Ex: modo escuro, responsividade, animações extras.
        
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/css.svg" width="50" height="50">
    
    - **index.css** e **App.css**
        - Arquivos de estilos globais.
        - `index.css` costuma carregar o Tailwind (`@tailwind base;`, etc).
        - `App.css` pode conter estilos complementares (mas com Tailwind, geralmente é pouco usado ou vazio).
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/react_ts.svg" width="50" height="50">
    
    - **App.tsx**
        - Componente principal da aplicação, onde você normalmente:
            - Define rotas
            - Gerencia temas
            - Organiza a estrutura da página base
        
        > 🎯 Pense no App.tsx como o coração da interface.
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/react_ts.svg" width="50" height="50">
    
    - **main.tsx**
        - É o **ponto de entrada** do React.
        - Aqui você geralmente encontra algo como:
        
        ```tsx
        import React from 'react';
        import ReactDOM from 'react-dom/client';
        import App from './App';
        
        ReactDOM.createRoot(document.getElementById('root')!).render(<App />);
        ```
        
        > ✅ Esse é o ponto onde o React “monta” o app na div id="root" do index.html.
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/typescript-def.svg" width="50" height="50">
    
    - **vite-env.d.ts**
        - Arquivo gerado automaticamente para fornecer **tipagens auxiliares** ao Vite e ao TypeScript.
        - Ex: habilita o uso correto de `import.meta.env`.
        
        > ✅ Nunca remova este arquivo, mas também raramente precisará alterá-lo.

## Back-end

<img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-server.svg" width="50" height="50">

- **server/**
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-node.svg" width="50" height="50">
    
    - **node_modules/**
        - Todas as dependências instaladas com `npm`.
        - **Nunca altere manualmente.**
        
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-src.svg" width="50" height="50">
    
    - **src/** *(a mais importante)*
        - Aqui fica o **código-fonte da aplicação NestJS**.
        - Normalmente contém:
            - `main.ts`: ponto de entrada da aplicação
            - `app.module.ts`: módulo raiz
            - Demais módulos: `dashboard/`, `login/`, `onboard/`, etc.
        
        > ✅ É aqui que vamos focar logo depois desta análise geral.
        > 
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-test.svg" width="50" height="50">
    
    - **test/**
        - Usada para testes de integração/end-to-end.
        - Criada automaticamente pelo Nest CLI.
        - Contém arquivos como `app.e2e-spec.ts`, `jest-e2e.json`.
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/git.svg" width="50" height="50">
    
    - **.gitignore**
        - Ignora arquivos/diretórios como `node_modules/`, `.env`, `dist/`, etc.
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/prettier.svg" width="50" height="50">
    
    - .**prettierrc**
        - Regras de formatação do código (ex: aspas simples, ponto e vírgula, largura de linha).
        - Integrado ao ESLint para manter padrão de escrita no time.
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/eslint.svg" width="50" height="50">
    
    - **eslint.config.mjs**
        - Configuração do ESLint para **garantir qualidade de código** com TypeScript + NestJS.
        - Define regras, ambientes, plugins, etc.
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/nest.svg" width="50" height="50">
    
    - **nest-cli.json**
        - Arquivo de configuração do **Nest CLI**.
        - Define o caminho raiz (`src/`), output de build (`dist/`) e assets.
        
        Exemplo comum:
        
        ```json
        {
          "collection": "@nestjs/schematics",
          "sourceRoot": "src"
        }
        ```
        
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/nodejs.svg" width="50" height="50">
    
    - **package.json** e **package-lock.json**
        - Definem os scripts, dependências e versão do backend.
        - `package-lock.json` trava as versões reais utilizadas.
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/readme.svg" width="50" height="50">
    
    - **README.md**
        - Explica como rodar o backend, rodar testes, instalar dependências, etc.
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/tsconfig.svg" width="50" height="50">
    
    - **tsconfig.build.json**
        - Usado para gerar a build (`dist/`).
        - Estende `tsconfig.json`, mas **exclui arquivos de teste**, por exemplo.
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/tsconfig.svg" width="50" height="50">
    
    - **tsconfig.json**
        - Configuração base do TypeScript.
        - Usado para desenvolvimento e compilação.
    

<img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-src.svg" width="50" height="50">

- **src/**
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-shared.svg" width="50" height="50">
    
    - **common/** – Recursos reutilizáveis
        - Código que **não pertence a um domínio específico**, mas que é útil em vários.
        - Ex: interceptadores globais, pipes de formatação, guards para rotas protegidas.
        
        > 🔁 Ideal para centralizar lógica transversal e evitar repetição de código.
        > 
        
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-config.svg" width="50" height="50">
    
    - **config/** – Configurações
        - Onde você pode definir arquivos como:
            - `database.config.ts`
            - `jwt.config.ts`
            - `env.validation.ts`
        - Usado com o pacote `@nestjs/config`.
        
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-database.svg" width="50" height="50">
    
    - **db/** – Banco de dados
        - Aqui você pode colocar:
            - Arquivos de configuração da conexão (TypeORM)
            - Entidades
            - Migrations
        
        <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/typescript.svg" width="50" height="50">
        
        - **typeorm.config.ts**
            - **Função:** Define a **configuração principal de conexão com o banco**.
            - Usado dentro do `AppModule` com `TypeOrmModule.forRoot(typeOrmConfig)`
        
        📁
        
        - **entities/**
            - **Função:** Contém as **entidades do TypeORM**, que representam tabelas do banco de dados.
            - Cada entidade é uma **classe decorada com `@Entity()`** e campos com `@Column()`.
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-connection.svg" width="50" height="50">
    
    - **integrations/** – Integrações externas
        - Ex: autenticação com Google, envio de SMS via Twilio, notificações via Firebase, etc.
        
        > ✅ Separar essas integrações mantém os domínios de negócio desacoplados de terceiros.
        > 
        
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-middleware.svg" width="50" height="50">
    
    - **middlewares/**
        - Middlewares baseados em Express, aplicados antes do ciclo NestJS.
        - Ex: logs simples, headers, bloqueio por IP, etc.
        
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-plugin.svg" width="50" height="50">
    
    - **modules/** – Domínios de negócio
        - Cada subpasta representa um **módulo autocontido**: controller, service, DTOs e module file.
        - Pronto para escalar com novos domínios como `onboard/`, `login/`, etc.
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/folder-utils.svg" width="50" height="50">
    
    - **utils/**
        - Funções genéricas que não se encaixam em nenhum domínio.
        - Ex: geração de UUID, cálculo de idade, tratadores de erro genéricos.
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/angular.svg" width="50" height="50">
    
    - **app.module.ts**
        - Módulo raiz, que importa os outros módulos (`AuthModule`, `UserModule`, etc.)
    
    <img src="https://raw.githubusercontent.com/material-extensions/vscode-material-icon-theme/a7405d9ef7692bade9b0964021e6fdf1762d6ded/icons/typescript.svg" width="50" height="50">
    
    - **main.ts**
        - Ponto de entrada da aplicação — inicializa o servidor NestJS