# Tutorial.dotNetCore.BlazorWebApp

Projeto de estudo em ASP.NET Core com Blazor, usando componentes Razor e modo interativo no servidor.

## Visão Geral

Esta aplicação é um template/tutorial de Blazor Web App com foco em:

- Estrutura base de um app Blazor com roteamento por componentes
- Renderização interativa no servidor (Interactive Server)
- Exemplo de estado local com evento de clique (página Counter)
- Exemplo de carregamento assíncrono com stream rendering (página Weather)
- Tratamento de erros e página de conteúdo não encontrado (404)
- Comportamento de reconexão de sessão/circuito do Blazor

## Tecnologias

- .NET 10 (`net10.0`)
- ASP.NET Core
- Blazor Web App
- Razor Components
- Bootstrap (estilos base)

## Como Funciona

A aplicação inicia em `Program.cs` registrando Razor Components com suporte interativo no servidor:

- `AddRazorComponents().AddInteractiveServerComponents()`
- `MapRazorComponents<App>().AddInteractiveServerRenderMode()`

Também há configurações importantes no pipeline HTTP:

- `UseExceptionHandler("/Error")` em ambiente não desenvolvimento
- `UseStatusCodePagesWithReExecute("/not-found")` para páginas não encontradas
- `UseHttpsRedirection()` e `UseAntiforgery()`

## Rotas e Páginas

- `/` - Home
- `/counter` - contador interativo com atualização de estado
- `/weather` - tabela de previsão do tempo com carregamento assíncrono
- `/Error` - página de erro
- `/not-found` - página de não encontrado

## Estrutura Principal

- `Program.cs`: configuração da aplicação e pipeline
- `Components/App.razor`: HTML base, assets e bootstrap do Blazor
- `Components/Routes.razor`: roteador principal e layout padrão
- `Components/Layout/MainLayout.razor`: layout principal com menu lateral
- `Components/Layout/NavMenu.razor`: navegação entre páginas
- `Components/Layout/ReconnectModal.razor`: modal de reconexão da sessão
- `Components/Layout/ReconnectModal.razor.js`: lógica de reconexão/retry/resume
- `Components/Pages/*.razor`: páginas da aplicação

## Executando Localmente

Pré-requisitos:

- SDK do .NET 10 instalado

Comandos:

```bash
dotnet restore
dotnet run
```

Depois, acesse a URL exibida no terminal (normalmente algo como `https://localhost:xxxx`).

## Objetivo do Projeto

Servir como base didática para entender os blocos essenciais de um Blazor Web App moderno com interatividade no servidor, organização por componentes e tratamento de cenários comuns de navegação, erro e reconexão.
