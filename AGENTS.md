# MotoRoute Site (hotsite) — guia de desenvolvimento

Landing page pública do MotoRoute (fase alfa), feita em **Astro** + **Tailwind CSS**.
Site estático de página única (`src/pages/index.astro`) montado a partir de componentes,
com um formulário de lista de espera que envia leads ao painel admin.

## Desenvolvimento

Ao iniciar o servidor de dev, use modo background:

```
astro dev --background
```

Gerencie o servidor com `astro dev stop`, `astro dev status` e `astro dev logs`.
Build/preview: `npm run build` (gera `./dist/`) e `npm run preview`.

## Estrutura

```
src/
  pages/index.astro     única página; monta os componentes na ordem da landing
  components/           um componente .astro por seção:
                        Header, Hero, PlanningMoment, Problem, Solution,
                        HowItWorks, RoadBand, AlphaFeatures, Credibility,
                        Roadmap, FAQ, Waitlist, Footer
  styles/               estilos globais / Tailwind
```

## Formulário de leads (integração crítica)

`Waitlist.astro` faz `POST /api/leads` no **painel admin** (`admin.motoroute.com.br`),
gravando na tabela `waitlist` do Supabase. Campos: nome, e-mail, WhatsApp, cidade,
mais `source` para atribuição de origem.

- Não alterar o contrato do POST sem alinhar com o admin (o endpoint valida CORS para `motoroute.com.br`).
- Fluxo completo lead → admin: [`treinamento/03-formulario-e-leads.md`](treinamento/03-formulario-e-leads.md).

## Editar conteúdo sem código

Textos, FAQ e roadmap ficam direto no HTML dos componentes `.astro`. Para não-devs, o
passo a passo seguro está em
[`treinamento/02-como-atualizar-conteudo.md`](treinamento/02-como-atualizar-conteudo.md)
— inclui o que **não** alterar sem o time técnico.

## Referências

- Especificação do hotsite (copy, design, seções): [`../docs/hotsite-alpha.md`](../docs/hotsite-alpha.md)
- Manual de marca: [`../docs/brand-manual.md`](../docs/brand-manual.md)
- Deploy: [`../docs/deploy-site.md`](../docs/deploy-site.md)
- Índice geral: [`../docs/README.md`](../docs/README.md)
- Docs do framework: https://docs.astro.build (routing, componentes, styling)
