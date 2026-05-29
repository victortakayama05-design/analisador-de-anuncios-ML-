# Analisador de Anúncio Mercado Livre

Ferramenta web gratuita que analisa anúncios do Mercado Livre e devolve **nota 0–100, correções acionáveis e título otimizado** — tudo determinístico, sem chamadas pagas de API.

> V1 foca em validação de tração orgânica. Categoria fixa: `CELULARES_SMARTPHONES`. Engine de regras 100% local + 8 páginas de SEO programático pra trazer tráfego.

---

## Rodar local

```bash
npm install
npm run dev          # http://localhost:3000
npm test             # 21 testes do motor de regras
```

**Não é necessária nenhuma variável de ambiente.** O app sobe e funciona 100%.

---

## Variáveis de ambiente (todas opcionais)

Ver `.env.example`. Resumo:

| Var | O que faz | Sem ela |
| --- | --- | --- |
| `NEXT_PUBLIC_SITE_URL` | URL canônica em produção (metadados, sitemap, robots). | Usa `http://localhost:3000`. |
| `DATABASE_URL` | Postgres p/ logar cada análise. Compatível com Supabase, Neon, qualquer Postgres. | Cai num adaptador **no-op** que loga no console. |

---

## Deploy na Vercel (free tier)

1. Crie um repositório no GitHub com este código.
2. Em `vercel.com`, importe o repo. O framework é detectado automaticamente (Next.js).
3. (Opcional) Em **Settings → Environment Variables**, adicione `NEXT_PUBLIC_SITE_URL` com o domínio final.
4. (Opcional) Adicione `DATABASE_URL` se quiser persistir as análises (Supabase / Neon — ambos têm free tier).
5. Deploy. A tabela `analyses` é criada na primeira chamada.

**Vercel Web Analytics** já vem ativo no layout — sem config.

---

## Estrutura

```
app/
  page.tsx                 # Home: hero + AnalyzerForm
  guias/page.tsx           # Índice dos guias de SEO
  guias/[slug]/page.tsx    # Cada guia (SSG)
  api/log/route.ts         # POST /api/log — captura de uso
  sitemap.ts / robots.ts   # gerados automaticamente
components/
  AnalyzerForm.tsx         # form client-side
  AnalysisReport.tsx       # nota + correções + título antes/depois
  SiteFooter.tsx
lib/
  rules/                   # motor determinístico (core)
    config.ts              # ← edite aqui: limites, termos, atributos
    types.ts               # AdInput, AnalysisResult, Rewriter
    title.ts attributes.ts keywords.ts
    rewriter-deterministic.ts
    analyze.ts             # orquestra tudo
    __tests__/             # vitest
  seo/topics.ts            # ← edite aqui: tópicos das páginas de SEO
  repo/                    # captura de uso degradável
    types.ts noop.ts postgres.ts index.ts
```

---

## Onde mexer

| Quer mudar... | Edite |
| --- | --- |
| Limite de caracteres do título | `lib/rules/config.ts` → `TITLE_LIMITS` |
| Lista de termos proibidos | `lib/rules/config.ts` → `BANNED_TITLE_TERMS` |
| Atributos da categoria | `lib/rules/config.ts` → `CATEGORY_ATTRIBUTES` |
| Palavras-chave centrais | `lib/rules/config.ts` → `CATEGORY_KEYWORDS` |
| Pesos da nota | `lib/rules/config.ts` → `SCORE_WEIGHTS` |
| Trocar de categoria | `lib/rules/config.ts` → `ACTIVE_CATEGORY` (também ajuste as listas acima) |
| Adicionar um novo guia de SEO | Adicione um item em `lib/seo/topics.ts`. Sitemap, robots e a rota se atualizam sozinhos. |

> ⚠️ Toda regra ou lista cuja exatidão depende de política atual do Mercado Livre vem marcada com `// VERIFICAR:` e data. **Confirme esses valores antes de ir pro ar.**

---

## Schema do Postgres

Criada automaticamente pela aplicação no primeiro `record()`:

```sql
CREATE TABLE IF NOT EXISTS analyses (
  id           BIGSERIAL PRIMARY KEY,
  created_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
  category     TEXT NOT NULL,
  title        TEXT NOT NULL,
  brand        TEXT,
  model        TEXT,
  attributes   JSONB NOT NULL DEFAULT '{}'::jsonb,
  description  TEXT,
  score        SMALLINT NOT NULL,
  score_title  SMALLINT NOT NULL,
  score_attrs  SMALLINT NOT NULL,
  score_kw     SMALLINT NOT NULL,
  email        TEXT,
  meta         JSONB NOT NULL DEFAULT '{}'::jsonb
);
```

---

## Roadmap (fora do escopo desta V1)

- Adapter `Rewriter` baseado em LLM (a interface já existe — `lib/rules/types.ts`).
- Mais categorias além de smartphones.
- Importação de anúncio por URL.
- Otimização em lote / catálogo (camada paga futura).
- Login / contas.

---

## Stack

Next.js 14 (App Router) · TypeScript · Tailwind CSS · Vitest · `postgres` (Porsager) · `@vercel/analytics`.
