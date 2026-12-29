# PD Gesso Financy · Arquitetura

> Gestão financeira e operacional para uma empreiteira de drywall. Projeto freelance, em produção.

**Estudo de caso completo, com telas:** [antonio-junior.vercel.app/projetos/pd-gesso-financy](https://antonio-junior.vercel.app/projetos/pd-gesso-financy)
**Portfólio:** [antonio-junior.vercel.app](https://antonio-junior.vercel.app)

O código-fonte pertence ao cliente e é privado. Este repositório documenta a arquitetura e as decisões de segurança.

---

## O problema

A empresa controlava obras, medições de equipe, despesas e retiradas dos sócios em planilhas, misturando o caixa da empresa com o pessoal.

## O que foi construído

Um sistema interno com contas a pagar e receber, fluxo de caixa, obras, equipe e medições, pró-labore e relatórios em PDF, separando o escopo da empresa do escopo pessoal dos sócios ("Modo Casa").

---

## Visão geral

```mermaid
flowchart LR
    U["Sócios e equipe"] --> N["Next.js (App Router)<br/>SSR + middleware de sessão"]
    N -- "chave pública + cookie de sessão" --> SB["Supabase"]
    SB --> AUTH["Supabase Auth"]
    SB --> DB[("PostgreSQL<br/>RLS: admin, manager, viewer")]
    SB --> RPC["Funções RPC<br/>fechamentos em transação"]
    N -- "operações de admin" --> EF["Edge Functions<br/>criar e excluir usuário"]
    EF -- "service_role (só no servidor)" --> DB
    EF --> AUTH
```

O fluxo no código segue `App Router → Views → Components → Services → Supabase`.

---

## Decisões de arquitetura e por que tomei cada uma

### 1. Autorização no banco
**Decisão:** as regras de acesso ficam em políticas RLS no PostgreSQL, com os papéis `admin`, `manager` e `viewer`. A interface só reflete as permissões.
**Por quê:** com Supabase, o navegador fala direto com o banco. Se a regra morasse só na tela, qualquer um com a chave pública poderia chamar a API e ler tudo. Com RLS, o banco recusa.

### 2. Chave privilegiada fora do navegador
**Decisão:** o cliente só tem a chave pública. Criar e excluir usuários, que exige a `service_role`, roda em Edge Functions autenticadas.
**Por quê:** a `service_role` ignora o RLS. Ela nunca pode chegar ao navegador.

### 3. Escopo pessoal isolado
**Decisão:** o "Modo Casa", com as finanças pessoais dos sócios, só é visível para administradores.
**Por quê:** a equipe precisa ver a operação da empresa, não a vida financeira dos donos.

### 4. Operações financeiras em transação
**Decisão:** fechamento de medições e geração de contas a pagar rodam em funções RPC no banco.
**Por quê:** um fechamento que grava a medição mas falha ao gerar a conta deixaria o caixa errado. Em transação, ou tudo acontece ou nada acontece.

### 5. Exclusão completa (LGPD)
**Decisão:** excluir um usuário remove o registro no Auth e o perfil relacionado.
**Por quê:** "desativar" não é apagar. Quando alguém sai, os dados pessoais saem junto.

---

## Stack

**Front-end e servidor:** Next.js (App Router, SSR), React 19, TypeScript, Tailwind CSS
**Back-end:** Supabase (Auth, PostgreSQL, Edge Functions, RPC)
**Dados:** PostgreSQL com RLS, 16 migrations versionadas
**Qualidade:** Vitest e Testing Library nos serviços financeiros, de obras e de equipe

## Meu papel

Projeto meu do início ao fim: levantamento com o cliente, modelagem do banco, interface, segurança e testes.

---

**Antonio Junior dos Santos** · Desenvolvedor Back-end e AI Engineer · Itajaí, SC
[Portfólio](https://antonio-junior.vercel.app) · [GitHub](https://github.com/Antonio-JDev) · [WhatsApp](https://wa.me/5547996362471)
