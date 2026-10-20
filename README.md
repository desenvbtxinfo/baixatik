# BaixaTik — GitHub Pages

Site estático para colar um link público do TikTok e tentar obter o vídeo por meio de um serviço/API externo.

## Publicar no GitHub Pages

1. Entre em https://github.com/ e crie um repositório novo, por exemplo `baixatik`.
2. Deixe o repositório como **Public** e crie-o.
3. Envie o arquivo `index.html` para a raiz do repositório:
   - Clique em **Add file** → **Upload files**.
   - Arraste `index.html` e confirme em **Commit changes**.
4. No repositório, abra **Settings** → **Pages**.
5. Em **Build and deployment**, escolha **Deploy from a branch**.
6. Selecione a branch `main` e a pasta `/(root)`, depois clique em **Save**.
7. Aguarde a publicação. O endereço costuma ser `https://SEU-USUARIO.github.io/baixatik/`.

## Importante

- GitHub Pages hospeda apenas arquivos estáticos; não executa backend ou funções de servidor.
- A página usa uma API externa de terceiros para tentar processar os links. Essa API pode ficar indisponível, impor limites, mudar de endereço ou bloquear requisições do navegador (CORS). A publicação no GitHub Pages não garante que o download funcionará sempre.
- Não coloque chaves secretas ou senhas no HTML público.
- Use apenas vídeos que você criou ou tem autorização para baixar e respeite direitos autorais e privacidade.
