# MotoRoute Site — Como Atualizar Conteúdo

## Princípio básico

O site é feito de **componentes Astro** — cada seção da página é um arquivo `.astro` separado na pasta `src/components/`. Para alterar o texto ou imagem de uma seção, basta editar o arquivo correspondente.

Você não precisa entender programação para a maioria das alterações. O HTML dentro dos componentes é direto: o que você vê no arquivo é o que aparece na página.

---

## Como editar um texto

Exemplo: alterar o texto da seção de FAQ.

1. Abra o arquivo `src/components/FAQ.astro`
2. Encontre o texto que você quer mudar (use Ctrl+F para buscar)
3. Altere o texto
4. Salve o arquivo
5. Se o servidor local estiver rodando (`npm run dev`), a página atualiza automaticamente no navegador

**Exemplo:** para mudar a pergunta "Como recebo o convite?" para "Como consigo acesso?", basta encontrar esse texto no arquivo e substituir.

---

## Como editar o formulário de lista de espera

O formulário fica em `src/components/Waitlist.astro`. Você pode:
- Alterar o título e subtítulo do formulário (texto normal)
- Alterar o texto do botão de envio
- Alterar a mensagem de sucesso após o envio

**Não altere** a parte de JavaScript que faz o envio dos dados — se errar, o formulário para de funcionar e os leads são perdidos.

---

## Como atualizar o FAQ

O FAQ (`src/components/FAQ.astro`) tem uma lista de perguntas e respostas. Para adicionar uma nova pergunta:

1. Encontre o bloco de uma pergunta existente (geralmente um `<div>` com pergunta e resposta)
2. Copie o bloco inteiro
3. Cole logo abaixo
4. Altere o texto da nova pergunta e resposta

Para remover uma pergunta, apague o bloco correspondente.

---

## Como atualizar o Roadmap

O roadmap (`src/components/Roadmap.astro`) lista as funcionalidades planejadas. Edite diretamente o texto dentro do arquivo para atualizar os itens.

---

## Publicar as alterações

Depois de editar os arquivos localmente, as mudanças precisam ser **publicadas** para aparecer no site real (`motoroute.com.br`). O processo é:

1. As alterações são enviadas para o repositório Git (pelo time técnico)
2. O site é publicado automaticamente via Vercel (serviço de hosting)
3. Em poucos minutos, a versão nova está no ar

Se você não tem acesso ao Git, envie os arquivos editados para o time técnico que faz a publicação.

---

## O que NÃO alterar sem falar com o time técnico

- Qualquer arquivo dentro de `src/pages/` (estrutura das páginas)
- O bloco de JavaScript no `Waitlist.astro` (integração com o admin)
- Arquivos de configuração: `astro.config.mjs`, `package.json`, `tsconfig.json`
- Qualquer arquivo que você não reconheça como texto da página
