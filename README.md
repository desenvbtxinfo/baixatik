# BaixaTik

Site estático e demonstrativo: você cola o link de um vídeo público do TikTok e ele tenta obter o arquivo por meio da API externa [TikWM](https://www.tikwm.com). Não é afiliado ao TikTok.

## Tecnologias

HTML, CSS e JavaScript em um único arquivo (`index.html`), sem etapa de compilação.

## Publicar no GitHub Pages

1. Abra **Settings → Pages**.
2. Em **Build and deployment**, escolha **Deploy from a branch**.
3. Selecione a branch `main` e a pasta `/(root)`, depois clique em **Save**.

O endereço costuma ser `https://SEU-USUARIO.github.io/baixatik/`.

## Limitações e privacidade

- Os links colados são enviados à TikWM, um serviço de terceiros.
- Essa API pode ficar indisponível, impor limites, mudar de endereço ou bloquear pedidos do navegador (CORS). O download pode não funcionar sempre.
- Não coloque chaves secretas ou senhas no HTML público.

## Uso responsável

Use apenas vídeos que você criou ou tem autorização para baixar e respeite direitos autorais e privacidade.
