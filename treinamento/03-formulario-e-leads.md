# MotoRoute Site — Formulário e Leads

## O que acontece quando alguém preenche o formulário?

```
1. Visitante preenche nome, e-mail, WhatsApp e cidade
2. Clica em "Quero acesso"
3. O site envia os dados para o painel admin (POST /api/leads)
4. O admin salva o lead no banco de dados com status "Novo"
5. A tela mostra uma mensagem de sucesso para o visitante
6. A equipe vê o novo lead no painel admin e inicia o contato
```

O visitante **não recebe e-mail automático** imediatamente — o contato é feito manualmente pela equipe pelo WhatsApp ou e-mail.

---

## O que fazer se alguém disser que preencheu mas não aparece no admin?

Pode ter ocorrido um erro no envio. Peça os dados à pessoa e cadastre manualmente no admin:

1. Acesse o painel admin
2. Clique em **Leads Alfa**
3. (Funcionalidade de cadastro manual a ser implementada) — por ora, entre em contato com o time técnico para inserir diretamente no banco

---

## O que o visitante vê depois de enviar?

Uma mensagem de confirmação na própria página: algo como "Obrigado! Você está na lista. Entraremos em contato em breve."

O visitante **não** recebe um e-mail de confirmação automático neste momento (esta funcionalidade pode ser adicionada no futuro).

---

## E se o formulário der erro?

Se o painel admin estiver fora do ar, o formulário mostra uma mensagem de erro genérica ao visitante. O lead **não é salvo** nesse caso.

Se isso acontecer:
1. Verifique se o painel admin está acessível (`admin.motoroute.com.br`)
2. Notifique o time técnico imediatamente
3. Se possível, colete os dados do lead interessado por outro canal (DM nas redes sociais, por exemplo) e cadastre manualmente depois

---

## Origem dos leads (campo "source")

O painel admin registra de onde veio cada lead com o campo `source`. O hotsite envia o valor `"hotsite"` automaticamente.

No futuro, diferentes campanhas de marketing poderão enviar valores diferentes (ex: `"instagram"`, `"google-ads"`, `"indicacao"`) para que a equipe saiba qual canal trouxe cada lead. Isso aparece no módulo **Cohorts** do admin.

---

## Perguntas frequentes

**Um lead me contou que preencheu duas vezes. O que fazer?**
Aparecem dois registros no admin com o mesmo e-mail. Pode deixar os dois — o sistema não bloqueia duplicatas. Na hora de convidar, convide apenas um dos registros e descarte o outro.

**Posso adicionar mais campos ao formulário?**
Sim, mas precisa de alteração no código do site e no admin simultaneamente. Solicite ao time técnico.

**Onde ficam os dados dos leads?**
No banco de dados Supabase, na tabela `waitlist`. O acesso é feito exclusivamente pelo painel admin — ninguém acessa o banco diretamente no dia a dia.
