# ISO Clínica Odontológica — Site institucional

Site estático (HTML, CSS e JavaScript puros), sem dependências ou etapa de build.

## Como executar

**Opção 1 — direto:** dê dois cliques em `index.html`.

**Opção 2 — servidor local (recomendado):**

```bash
cd iso-clinica
python3 -m http.server 8080
# abra http://localhost:8080
```

## Estrutura

```
iso-clinica/
├── index.html
├── 404.html          ← página de erro
├── robots.txt        ← Google (troque o domínio)
├── sitemap.xml       ← Google (troque o domínio)
├── .htaccess         ← só para hospedagem Apache/cPanel
├── css/style.css
├── js/config.js      ← WhatsApp, Instagram e endereço (editável)
├── js/main.js
├── images/           ← ilustrações SVG (hero, tratamentos, galeria, favicon)
└── README.md
```

## Como personalizar

- **Instagram:** em `js/config.js`, preencha `instagramUrl` com o link oficial (ex.: `https://www.instagram.com/perfil/`). O botão da seção Contato e o link do rodapé aparecem automaticamente. Enquanto estiver vazio, nada é exibido além de "Em breve".
- **WhatsApp:** número e mensagem padrão ficam em `js/config.js`.
- **Fotografias reais:** substitua os arquivos em `images/` mantendo o mesmo nome (ou troque o `src` no HTML). Ao usar fotos reais da clínica, atualize também os textos "ilustração" da galeria.
- **Domínio:** ao publicar, troque `SEU-DOMINIO.com.br` por o endereço real em `robots.txt` e `sitemap.xml`.
- **Publicação:** envie a pasta inteira para qualquer hospedagem estática (Netlify, Vercel, Cloudflare Pages, GitHub Pages ou hospedagem tradicional).

## Observações

- As imagens são **ilustrações originais** em SVG, identificadas como ilustrativas no site. Não são fotografias da clínica nem resultados de pacientes.
- Nenhum depoimento, prêmio, número de pacientes, nome de profissional ou história foi inventado.
- Os textos dos tratamentos são descrições gerais; revise-os com a clínica antes de publicar.
- Fontes (Google Fonts) e mapa (Google Maps) exigem conexão com a internet.
