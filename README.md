# Dream Team - II Hackathon SIMPEI

II Simpósio Brasileiro de Empreendedorismo e Inovação (UFOP / Propei / EMBRAPII UFOP).

- Data: sábado, 28/11/2026
- Local: Centro de Convenções Alphonsus de Guimarães, Mariana-MG
- Credenciamento 8h, briefing do desafio 9h, premiação e encerramento 17h

O desafio será divulgado no briefing. Este repositório recebe o projeto da equipe.

## Requisitos do pitch

- QR code no pitch (slide final) apontando para a nossa solução: https://simpei.estudiocrivy.com.br
- Live demo da solução durante a apresentação, com a solução já no ar e testada antes de subir ao palco.

## Referência de estrutura (site do hackathon anterior)

Base: https://deolhonofogo.estudiocrivy.com.br
- Páginas: Início (`/`, hero + seções de explicação), página da solução principal (`/globo`, a demo interativa), Método (`/metodo`), Referências (`/referencias`), Time (`/time`), Pitch (`/pitch`, vídeo curto + roteiro).
- Tecnologia: Next.js (export estático) nas páginas de texto, `lang="pt-BR"`, fonte Figtree, i18n próprio em `/i18n/i18n.js`; a demo principal é uma página HTML própria com bibliotecas via CDN.
- Home em seções curtas com títulos em forma de pergunta/afirmação, um CTA fixo para a demo e uma interação de 1 clique no hero.
