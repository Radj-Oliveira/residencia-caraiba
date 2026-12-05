# Residência Caraíba

Site conceitual de uma residência de alto padrão no Vale do São Francisco, uma homenagem ao Nordeste.

A página conta a casa como um filme: ao rolar, a câmera dá a volta inteira na casa, a porta se abre e o passeio segue por dentro, até a piscina de frente para o vale. Depois vêm a ficha da casa, os detalhes, a localização e o agendamento de visita.

**Projeto conceitual criado em 3D. A casa, os números e a imobiliária "Vista Alta Imóveis" são fictícios.**

## Como ver

- No ar: https://radj-oliveira.github.io/residencia-caraiba/
- No computador: sirva esta pasta com qualquer servidor local (por exemplo `python -m http.server`) e abra o endereço no navegador. Abrir o `index.html` direto do disco não carrega as imagens.

## O que tem aqui

- `index.html`: o site inteiro (texto, estilo e código).
- `quadros/`: as imagens das cenas em três tamanhos (2560, 1920 e 1080 px); o site escolhe o tamanho pela tela.
- `fotos/`: fotos fixas da ficha, dos detalhes, da visita e do rodapé.
- `fontes/` e `js/`: as letras e as bibliotecas de animação (GSAP, ScrollTrigger e Lenis), sem depender de internet.
