# Patrimônio em Foco — Vercel

## Correção do deploy

Este projeto foi ajustado para usar Vite + React como build estático no Vercel.
O deploy anterior usava TanStack Start/Nitro e podia devolver `index.html` com
MIME `text/html` quando o navegador solicitava um módulo JavaScript.

### Vercel
- Framework Preset: Vite
- Build Command: `npm run build`
- Output Directory: `dist`
- Install Command: `npm install`

O `vercel.json` já contém essas configurações.

### GitHub
Substitua o conteúdo do repositório pelos arquivos desta versão corrigida.
Depois faça um novo deploy no Vercel.

### Importante
Se o projeto já estiver conectado ao Vercel, não é necessário criar outro projeto.
Após enviar os arquivos, use Redeploy e, se disponível, marque para limpar o cache
do build.
