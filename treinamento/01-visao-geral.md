# MotoRoute Site — Visão Geral

## O que é o hotsite?

O hotsite (`motoroute.com.br`) é a **página de apresentação pública** do MotoRoute. É a primeira coisa que um visitante vê antes de criar uma conta. Seu objetivo principal é:

1. Explicar o que é o MotoRoute e por que ele é diferente
2. Convencer o visitante de que vale a pena pedir acesso
3. **Capturar o lead**: fazer o visitante preencher o formulário de lista de espera

Ele não tem login, não tem área de usuário, não tem conteúdo dinâmico — é uma página estática de marketing.

---

## Tecnologia usada

| Tecnologia | Para quê serve |
|---|---|
| **Astro** | Framework para sites estáticos (muito rápido, SEO-friendly) |
| **HTML / CSS** | Estrutura e estilo das páginas |
| **JavaScript** | Interatividade mínima (formulário, animações simples) |

O site é completamente estático: não tem servidor rodando, não tem banco de dados próprio. O único elemento dinâmico é o formulário de lista de espera, que envia os dados para o painel admin.

---

## Onde fica o código?

```
C:\Users\rossi\Dev\MotoRoute\motoroute-site\
```

---

## Como rodar localmente?

```bash
cd motoroute-site
npm run dev
```

O site abre em `http://localhost:4321` (porta padrão do Astro).

---

## Estrutura da página

A página é composta por seções empilhadas verticalmente, cada uma num componente `.astro` separado:

| Componente | O que o visitante vê |
|---|---|
| `Hero.astro` | Headline principal + botão de chamada para ação |
| `Problem.astro` | "O problema que o MotoRoute resolve" |
| `Solution.astro` | Como o MotoRoute resolve esse problema |
| `HowItWorks.astro` | Passo a passo de como usar |
| `AlphaFeatures.astro` | Funcionalidades do alfa |
| `PlanningMoment.astro` | Momento emocional de planejamento de viagem |
| `Credibility.astro` | Prova social, números, depoimentos |
| `Roadmap.astro` | O que vem por aí |
| `FAQ.astro` | Perguntas frequentes |
| `Waitlist.astro` | **Formulário de lista de espera** (o mais importante) |
| `Header.astro` | Cabeçalho com logo e navegação |
| `Footer.astro` | Rodapé com links e redes sociais |
| `RoadBand.astro` | Faixa decorativa entre seções |

---

## O formulário de lista de espera

O componente `Waitlist.astro` é o coração do hotsite. Ele coleta:
- Nome completo
- E-mail
- WhatsApp
- Cidade

Ao enviar, os dados vão para o painel admin (`POST /api/leads`), onde aparecem como um novo **lead** para a equipe processar.

---

## Próximos documentos desta pasta

- `02-como-atualizar-conteudo.md` — como editar textos e imagens do site
- `03-formulario-e-leads.md` — como o formulário funciona e o que acontece com os dados
