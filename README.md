# Guia Completo de Mecânica Industrial

App web instalável (PWA) de consulta diária: **93 fichas técnicas** em **17 tópicos** de mecânica industrial e manutenção de máquinas, com busca instantânea, favoritos e funcionamento offline.

## Como publicar no GitHub Pages

1. Crie um repositório no GitHub (ex.: `guia-mecanica`).
2. Envie estes arquivos para a raiz do repositório: `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`.
3. No repositório: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, pasta `/ (root)`. Salve.
4. Aguarde alguns minutos e abra o link publicado (formato `https://SEU-USUARIO.github.io/guia-mecanica/`).

## Como instalar no celular

- **Android (Chrome):** abra o link → menu ⋮ → **Instalar app** / **Adicionar à tela inicial**.
- **iPhone (Safari):** abra o link → botão **Compartilhar** → **Adicionar à Tela de Início**.

Depois de aberto uma vez com internet, o guia funciona **offline** (service worker com cache). Favoritos ficam salvos no aparelho (localStorage).

## Conteúdo

Tópicos: Hidráulica, Pneumática, Bombas, Redutores, Rolamentos e Mancais, Lubrificação, Metrologia, Desenho Técnico, Comandos Elétricos, Motores, Inversores, Alinhamento e Balanceamento, Vibração, PCM, Segurança NR-10/NR-12, Ferramentas, Elementos de Máquinas.

Cada ficha traz diagrama esquemático original, para que serve, onde encontrar, como reconhecer, como funciona, símbolo quando houver, defeitos comuns e o que verificar, cuidados de segurança e um resumo "guarde isso". Exemplos de cálculo são didáticos. Confirme sempre o manual do fabricante e os procedimentos de segurança da planta antes de intervir.
