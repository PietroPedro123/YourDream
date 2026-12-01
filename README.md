# YOUR DREAM — Personalizador 3D de chuteiras

Projeto escolar: site de uma marca fictícia de chuteiras personalizáveis, com personalizador 3D (Three.js), carrinho e pagamento simulado.

## Como publicar no GitHub Pages
1. Suba todos os arquivos deste repositório (incluindo a pasta `assets/`).
2. No GitHub: **Settings → Pages → Source: Deploy from a branch → main / (root)**.
3. Acesse o link gerado (`https://SEU-USUARIO.github.io/NOME-DO-REPO/`).

## Rodar no computador
Abrir o `index.html` direto (duplo clique) não carrega os modelos 3D, porque o navegador bloqueia a leitura de arquivos locais. Use um servidor local:
```
python -m http.server 8000
```
e abra `http://localhost:8000`.

## Estrutura
- `index.html` — site completo (HTML, CSS e JavaScript).
- `assets/*.geo.txt` — geometria dos modelos 3D.
- `assets/*_detail.jpg`, `*_normal.jpg`, `*_zone.png` — texturas, relevo e mapa das partes pintáveis.
- `assets/*.json` — dados do solado e posição dos logotipos.

## Créditos
- “Blue Nike soccer cleat” por rapideyecreative / KIRI Engine — licença CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Modificado: cores por partes, remoção das marcas originais e aplicação do logotipo YOUR DREAM.
- Modelo de chuteira clássica em couro de terceiros, modificado da mesma forma.
- As marcas originais não têm relação com a YOUR DREAM. Projeto demonstrativo, sem vendas reais.
