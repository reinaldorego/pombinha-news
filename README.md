# Pombinha News v2 — demonstração

Versão estática para Vercel. Para publicar, importe este repositório no Vercel, use a pasta raiz como diretório do projeto e o preset `Other`, sem comando de build, instalação personalizada ou variáveis de ambiente. `index.html` é servido diretamente.

## Funcionamento
- Notícias iniciais fictícias; layout original preservado.
- Denúncias, votação, ranking e publicação armazenados em localStorage, neste navegador e origem.
- Botão modo editor simula moderação, sem autenticação. Não é seguro para produção.
- Compartilhamento envia o endereço da página, não os dados locais.
- Capas PNG via Canvas e download nativo; narração depende das vozes do navegador.
- Google Fonts é opcional; há fontes alternativas no CSS.
- Não existe backend, sincronização entre dispositivos nem coleta de denúncias por um editor remoto. Não inclua informações pessoais ou acusações reais.

Para restaurar a demonstração, limpe os dados deste site no navegador.
