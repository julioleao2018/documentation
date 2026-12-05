# Documentação da SaphiraPay

Documentação **pública** da SaphiraPay, para clientes: lojistas que usam o painel e desenvolvedores que integram a
loja. Feita com [Mintlify](https://mintlify.com): este repositório guarda só conteúdo (MDX) e configuração.

> **Só entra aqui o que um cliente precisa saber.** Como rodar o app, operar o backoffice, detalhes de segurança
> (limites, cookies, rotas internas) e a API interna do painel ficam no repositório do app, em `README.md`,
> `docs/` e `api/openapi.yaml`. Na dúvida, pergunte: "isto ajuda um cliente ou um atacante?".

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
├── pages/            # conteúdo: Documentação, referencia/ (Introdução da API) e changelog.mdx
├── openapi.yaml      # API pública /v1: gera os endpoints da aba Referência da API
├── images/           # imagens e capturas usadas nas páginas
├── logo/             # logo para tema claro e escuro
├── docs.json         # configuração do Mintlify (tema, cores, navegação)
└── favicon.svg
```

## Escrever

- Uma página nova é um `.mdx` em `pages/` e uma linha na aba certa (`navigation.languages[0].tabs`) do `docs.json`.
- Mudou a API pública: atualize o `openapi.yaml` e acrescente um `<Update>` no topo de `pages/changelog.mdx`.
- Fluxogramas: bloco ` ```mermaid `.
- Componentes: `<Columns>`/`<Card>`, `<Steps>`/`<Step title>`, `<Note>`, `<Info>`, `<Warning>`, `<Check>`, `<Danger>`.
- Ícones: [Lucide](https://lucide.dev/icons), pelo nome (`icon: shield-check`).
- `llms.txt`, `llms-full.txt` e a versão `.md` de cada página são gerados pelo Mintlify na publicação.

## Publicar

Requer uma conta no Mintlify ligada a este repositório (plano gratuito: hospedagem, domínio próprio e até 5
editores). Cada push na `main` publica.

## Próximos passos

- Abas **SDKs**, **CLI** e **Ferramentas**, quando existirem.
- **SDKs**, quando existirem, cada um no seu repositório.
