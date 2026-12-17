# Cazumbá

SaaS multi-tenant e whitelabel de gestão, estoque e loja para pequenos negócios.

## O problema
Pequenos negócios e ateliês controlam estoque, custo e precificação em planilhas,
e vendem em vários canais (loja própria + marketplaces) sem um sistema que
mantenha estoque e pedidos sincronizados.

## O que faz
- Gestão de catálogo, estoque e precificação com margem
- Controle de estoque por movimentos (modelo livro-razão)
- Loja pública por tenant, **whitelabel** (marca, tema e domínio próprios)
- Integração com marketplaces — **Mercado Livre** (Shopee/TikTok no roadmap)
- Multi-tenant: uma base, vários negócios

## Stack
- **Front/app** — React + TanStack Router + Vite
- **Dados** — Supabase (Postgres, auth, storage, RLS)
- **Pagamentos** — InfinitePay
- **Deploy** — Vercel / Cloudflare

## Status
Em desenvolvimento ativo. Portado de um app single-tenant (Cazumbá Ateliê) para
uma plataforma multi-tenant whitelabel.

## Loja ao vivo

Vitrine real rodando na plataforma — [cazumbatelie.com.br](https://www.cazumbatelie.com.br):

[![Loja Cazumbá Ateliê](assets/cazumba-loja.png)](https://www.cazumbatelie.com.br)

## Gestão

Painel multi-tenant — estoque, materiais, produtos, coleções e pedidos:

![Dashboard da Gestão](assets/cazumba-gestao.png)

Catálogo com custo, lucro, preço de venda e estoque por produto:

![Produtos e estoque](assets/cazumba-produtos.png)

## A plataforma

Site do produto — [cazumbasoft.com](https://cazumbasoft.com):

[![Cazumbá Software](assets/cazumba-plataforma.png)](https://cazumbasoft.com)

> _Código-fonte privado. Este repositório é a documentação pública do produto._
