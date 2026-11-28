# Organizaê — protótipo PWA

Protótipo funcional do MVP do Organizaê (projeto acadêmico GPNTI/IFRJ).
Dados fictícios, salvos apenas no navegador de quem usa (localStorage).

## Como publicar (qualquer uma das opções)

O app precisa estar em um endereço HTTPS para poder ser instalado.

1. **Netlify Drop (mais simples):** acesse https://app.netlify.com/drop e arraste esta pasta inteira.
   Em segundos você recebe um link `https://...netlify.app`.
2. **GitHub Pages:** crie um repositório, envie todos os arquivos desta pasta e ative
   *Settings → Pages → Deploy from branch (main / root)*.
3. **Vercel:** importe a pasta como projeto estático, sem configuração.

## Como instalar no celular

- **Android (Chrome):** abra o link e toque em *Instalar app* (ou menu ⋮ → *Instalar aplicativo*).
- **iPhone (Safari):** abra o link → *Compartilhar* → *Adicionar à Tela de Início*.
- **Computador (Chrome/Edge):** ícone de instalar na barra de endereço.

Depois do primeiro acesso, o app abre mesmo sem internet.

## Arquivos

- `index.html` — o aplicativo (interface, dados de exemplo e lógica)
- `manifest.webmanifest` — nome, cores e ícones do app instalado
- `sw.js` — service worker (funcionamento offline)
- `icons/` — ícones do app

## Módulos do protótipo

Início (painel), Financeiro, Clientes, Serviços e OS, Quadro de tarefas (Kanban),
Agenda, Obrigações do MEI (DAS, DASN-SIMEI e limite anual), Relatórios e Configurações.

Em *Configurações* é possível restaurar os dados de exemplo ou começar do zero.
