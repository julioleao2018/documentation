# Documentação da SaphiraPay

Documentação oficial da SaphiraPay: conceitos, guias e referência da API, em português.
Feita com [Mintlify](https://mintlify.com): este repositório guarda só conteúdo (MDX) e configuração.

## Rodar localmente

Requisito: Node 20.17 ou mais novo (exceto Node 25).

```bash
npm install
npm run dev          # http://localhost:3400
```

Antes de abrir um PR:

```bash
npm run validate      # configuração, MDX e build
npm run broken-links  # links internos
```

## Estrutura

```
.
├── pages/            # conteúdo principal (introdução, primeiros passos, conceitos)
├── api-reference/    # visão geral da API; as rotas são geradas do openapi.yaml
├── images/           # imagens e capturas usadas nas páginas
├── logo/             # logo para tema claro e escuro
├── docs.json         # configuração do Mintlify (tema, cores, navegação)
├── favicon.svg
└── openapi.yaml      # contrato da API, copiado do repositório do app
```

## Atualizar a referência da API

O contrato vive no repositório do app (`api/openapi.yaml`). Com os dois repositórios lado a lado na mesma pasta:

```bash
npm run sync:openapi                         # copia de ../saphirapay/api/openapi.yaml
npm run sync:openapi -- caminho/openapi.yaml # ou de outro lugar
```

## Escrever

- Uma página nova é um `.mdx` em `pages/` e uma linha em `navigation` no `docs.json`.
- Componentes: `<Columns>`/`<Card>`, `<Steps>`/`<Step title>`, `<Note>`, `<Info>`, `<Warning>`, `<Check>`, `<Danger>`.
- Ícones: [Lucide](https://lucide.dev/icons), pelo nome (`icon: shield-check`).
- `llms.txt`, `llms-full.txt` e a versão `.md` de cada página são gerados pelo Mintlify na publicação.

## Publicar

Requer uma conta no Mintlify ligada a este repositório (plano gratuito: hospedagem, domínio próprio e até 5
editores). Cada push na `main` publica.

## Pendências conhecidas

- Os endereços das rotas da API vêm do `summary` do OpenAPI e ficam com acentos. A API pública (etapa de
  pagamentos) deve nascer com `operationId` e resumos curtos pensados para URL.
