# MotoRoute — Hotsite

Landing page pública do MotoRoute durante o alfa: explica a proposta, transmite
confiança e captura interessados (lista de espera). O formulário envia os leads
para o painel admin via `POST /api/leads`.

**Stack:** Astro · Tailwind CSS · site estático com formulário dinâmico · Vercel.

## Rodar localmente

```bash
npm install
npm run dev      # http://localhost:4321
```

> Ao iniciar o servidor de dev, prefira o modo background — ver [`AGENTS.md`](AGENTS.md).

## Documentação

- [`treinamento/01-visao-geral.md`](treinamento/01-visao-geral.md) — o que é o hotsite
- [`treinamento/02-como-atualizar-conteudo.md`](treinamento/02-como-atualizar-conteudo.md) — editar textos/imagens sem código
- [`treinamento/03-formulario-e-leads.md`](treinamento/03-formulario-e-leads.md) — fluxo do formulário → admin
- [`AGENTS.md`](AGENTS.md) — guia para desenvolvimento / agentes de IA
- Deploy: [`../docs/deploy-site.md`](../docs/deploy-site.md) · Spec: [`../docs/hotsite-alpha.md`](../docs/hotsite-alpha.md)
- Índice geral da documentação: [`../docs/README.md`](../docs/README.md)
