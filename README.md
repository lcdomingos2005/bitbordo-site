# BITBORDO · site

Página "Em breve" da BITBORDO, publicada pelo GitHub Pages em https://bitbordo.com.br.

## Segurança
- `index.html` tem uma Content-Security-Policy (meta tag) que só deixa rodar o script da própria página
  (liberado pelo hash `sha256`) e só carrega fontes do Google Fonts. **Ao mudar o `<script>`, recalcule o hash**
  e atualize a meta tag; senão a bússola para de ser desenhada.
- Sem formulários, cookies, rastreadores ou dados de clientes nesta página.
- `.well-known/security.txt` diz como avisar a loja sobre falhas de segurança.
- Nada de senhas, chaves ou tokens neste repositório (ele é público).
