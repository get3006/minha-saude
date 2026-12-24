MINHA SAUDE - WEBAPP (PWA)

Ficheiros: index.html, manifest.webmanifest, service-worker.js, icons/

COMO TESTAR NO COMPUTADOR
1. Descompacte o ZIP.
2. Abra um terminal dentro da pasta MyHealth_WebApp.
3. Execute: python -m http.server 8000
4. Abra: http://localhost:8000

COMO TESTAR NO TELEMOVEL
1. Publique o conteudo desta pasta num servidor HTTPS (por exemplo GitHub Pages ou Netlify).
2. Abra o URL HTTPS no Chrome (Android) ou Safari (iPhone).
3. Android: menu do navegador > Instalar aplicacao / Adicionar ao ecra inicial.
4. iPhone: Partilhar > Adicionar ao ecra principal.

IMPORTANTE
- Abrir index.html diretamente como ficheiro permite ver a pagina, mas nao instala o PWA nem ativa o modo offline.
- Dados guardados no armazenamento local do navegador/dispositivo. Nao existe sincronizacao entre dispositivos nem com a versao desktop.
- Use Definicoes > Exportar dados para criar copias de seguranca antes de limpar o navegador ou trocar de aparelho.
- Para testar em telemovel por IP local sem HTTPS, o PWA pode nao ser instalavel; use um alojamento HTTPS.
