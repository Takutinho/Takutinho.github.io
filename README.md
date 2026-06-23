# Site público do Vtuber App

Este pacote contém as páginas exigidas no cadastro do aplicativo TikTok:

- `index.html` — site oficial do serviço;
- `termos.html` — Termos de Serviço;
- `privacidade.html` — Política de Privacidade;
- `.nojekyll` — evita processamento adicional do GitHub Pages.

## Antes de publicar

Abra os arquivos `termos.html` e `privacidade.html` e substitua todas as ocorrências abaixo por um e-mail real que você monitora:

`SEU_EMAIL_DE_CONTATO@exemplo.com`

Não publique o site com esse marcador de exemplo.

## Publicação no GitHub Pages

1. Crie um repositório público com o nome exato `Takutinho.github.io`.
2. Envie todos os arquivos deste pacote para a raiz do repositório.
3. No repositório, abra **Settings > Pages**.
4. Em **Build and deployment**, escolha:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/(root)`
5. Salve e aguarde a publicação.

As URLs esperadas serão:

- Site: `https://takutinho.github.io/`
- Termos: `https://takutinho.github.io/termos.html`
- Privacidade: `https://takutinho.github.io/privacidade.html`

## TikTok Developer Portal

Use:

- Website URL: `https://takutinho.github.io/`
- Terms of Service URL: `https://takutinho.github.io/termos.html`
- Privacy Policy URL: `https://takutinho.github.io/privacidade.html`

Depois, use a opção **URL properties** do TikTok para verificar a propriedade dessas URLs. O TikTok pode fornecer um arquivo de verificação; coloque-o na raiz deste repositório e publique novamente.
