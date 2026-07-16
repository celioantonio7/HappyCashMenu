# HappyCash Menu

Cardapio digital, QR de mesa e fluxo publico de pedidos extraido da base atual do HappyCash.

Este repositorio foi separado para manter Menu/Food fora do foco atual do HappyCash ERP e do HappyCashSite. Ele fica publico e independente, sem `.env`, sem `.vercel`, sem build antigo e sem apontar automaticamente para a producao do HappyCash.

## Status

- Codigo extraido da pasta `happycashmenu` do monorepo HappyCash.
- Repositorio independente para manutencao futura.
- Arquivos `.env`, `.env.local`, `.vercel`, `dist`, `build` e `node_modules` nao fazem parte da publicacao.
- Nenhuma chave privada deve ser colocada aqui.

## O que existe aqui

- Cardapio digital responsivo.
- QR de mesa e experiencia publica de pedido.
- Integracao preparada para Supabase proprio por variaveis locais.
- Interface React + Vite + Tailwind.

## Requisitos

- Node.js 20 ou superior.
- npm 10 ou superior.
- Projeto Supabase proprio, caso queira usar banco/auth/pedidos.

## Rodando localmente

```bash
npm install
npm run dev
```

O Vite vai informar a URL local. Se a porta padrao estiver ocupada, ele usa a proxima porta livre.

## Build

```bash
npm run build
npm run preview
```

## Variaveis de ambiente

Nao committe arquivos `.env`. Para conectar a um backend proprio, crie localmente um `.env.local` com:

```bash
VITE_SUPABASE_URL=
VITE_SUPABASE_PUBLISHABLE_KEY=
```

Configure secrets somente no provedor correto, nunca no repositorio.

## Deploy

Este repositorio nao vem conectado a Vercel. Se precisar publicar:

1. Crie um projeto separado na hospedagem desejada.
2. Configure as variaveis no painel da hospedagem.
3. Use `npm run build` como comando de build.
4. Use `dist` como pasta de saida.

## Seguranca

- Nao reutilize as chaves do HappyCash ERP.
- Nao committe `.env`, tokens ou secrets.
- Use um banco proprio para Menu se o produto voltar a ser ativado.
- Revise permissoes e RLS antes de liberar pedidos publicos.

## Separacao do HappyCash ERP

O HappyCash ERP e o HappyCashSite continuam no monorepo principal. O Menu fica separado para nao misturar banco, deploy e manutencao com o ERP.
