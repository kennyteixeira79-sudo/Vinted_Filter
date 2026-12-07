# Vinted_Filter

Userscript para o Safari no iPhone que filtra a Vinted por país do vendedor (Portugal por omissão).

- Põe uma etiqueta com o país em cada artigo (verde = o teu país, laranja = outros).
- Esconde ou esbate os artigos de outros países; o botão "Outros" no painel alterna entre esconder, esbater e desligado.
- Consulta o país uma vez por vendedor (`/api/v2/users/{id}`), guarda-o 90 dias e respeita o limite de pedidos da Vinted.

## Instalar no iPhone

1. Instala a app **Userscripts** (App Store, gratuita).
2. Definições → Apps → Safari → Extensões → Userscripts: ativa e permite em `vinted.pt`.
3. Abre a app Userscripts uma vez e escolhe a pasta dos scripts.
4. No Safari abre
   `https://raw.githubusercontent.com/kennyteixeira79-sudo/Vinted_Filter/main/vinted-filter.user.js`
   e instala pela extensão Userscripts.
   (Só funciona com o repositório público. Se for privado, cria um script novo na app e cola o conteúdo de `vinted-filter.user.js`.)
5. Abre `www.vinted.pt` no Safari (não na app da Vinted).

## Limitações

- Depende de dados internos da Vinted; se a Vinted mudar o site, pode deixar de funcionar.
- Na primeira pesquisa de uma categoria cheia, alguns artigos ficam com "…" uns segundos enquanto os vendedores são consultados.
