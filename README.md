# Pixel Studio

Editor de pixel art gratuito que roda direto no navegador, no computador e no celular. Sem instalar nada e sem criar conta.

**[▶ Usar online](https://artpixel.htmly.com.br/)**

![Pixel Studio](Screenshot_20260909-115732.jpg)

## O que dá para fazer

### Desenhar
- 15 ferramentas: lápis, borracha, balde, varinha mágica, linha, retângulo, círculo, elipse, degradê com dithering, seleção, laço, mover, conta-gotas, texto e tile para level design
- Pixel perfect, espelhamento horizontal e vertical, snap, grade ortogonal e isométrica e minimapa
- Padrões de pincel, pincel criado a partir da seleção e suavização de traço
- Forma mágica: desenhe uma linha, retângulo, círculo ou triângulo à mão e ele ajusta para a forma limpa, com botão para voltar ao seu traço original

### Assistente ✨
Recursos automáticos para quem está começando ou quer ganhar tempo, todos no menu **✨ Assistente**:

- **Montar personagem**: escolha corpo, tom de pele, cabelo, roupa e cores, ou toque em sortear. O personagem nasce em camadas separadas, prontas para editar
- **Animação em um toque**: transforma seu personagem parado em animação de andar, pular ou piscar, criando os frames sozinho
- **Desenhe passo a passo**: guias na tela para desenhar gato, casa, árvore, personagem, peixe, flor e carro em 4 passos. O guia não entra no desenho, é só para seguir o traço
- **Crie seu próprio guia** a partir do seu desenho, salve em arquivo e envie para outra pessoa abrir no Pixel Studio dela
- **Foto em pixel art**: transforma uma foto usando as cores da paleta atual, com prévia antes de aplicar e escolha do tamanho da tela
- **Sombra automática**: sombreia conforme a direção da luz, numa camada separada chamada Sombra e com controle de força, sem estragar o desenho original

### Camadas e histórico
- Camadas com opacidade, trava de alpha e modos de mistura
- Camada de referência para decalcar uma imagem
- Histórico com desfazer e refazer, com painel para voltar a qualquer passo
- Salvamento automático no navegador e galeria de projetos

### Animar
- Frames com onion skin do anterior, do próximo ou dos dois
- FPS geral ou duração individual por frame
- Marcadores para trechos da animação, como corrida ou ataque
- Reprodução normal e em ping-pong
- E para quem não quer animar frame a frame, a Animação em um toque cria andar, pular e piscar automaticamente

### Paletas
- 27 paletas prontas, incluindo Game Boy, PICO-8, Commodore 64 e Sweetie 16, com busca e filtro por quantidade de cores
- Criar, salvar, editar e apagar suas próprias paletas
- Importar e exportar em .gpl, .pal, .aseprite e .aco
- Gerar rampa de sombreamento e converter o desenho inteiro para a paleta

### Exportar
- PNG do frame atual
- Sequência de PNGs, GIF animado e spritesheet horizontal, vertical ou em grade
- Escala de 1x até 8x, fundo transparente e JSON de coordenadas para usar em engines de jogo

## Como usar

**Online:** abra [artpixel.htmly.com.br](https://artpixel.htmly.com.br/) e comece a desenhar.

**No seu computador:** baixe este repositório e abra o arquivo `Index.html` no navegador. Não precisa instalar nada. Só a exportação em GIF e a fonte do visual precisam de internet.

Seu desenho é salvo automaticamente no próprio navegador. Para não perder um projeto, exporte o PNG ou salve na galeria antes de limpar os dados do navegador.

## Atalhos principais

| Tecla | Ação |
| --- | --- |
| B | Lápis |
| E | Borracha |
| G | Balde |
| W | Varinha mágica |
| L, R, C, O | Linha, retângulo, círculo e elipse |
| D | Degradê |
| S, Q, M | Seleção, laço e mover |
| I ou Alt | Conta-gotas |
| T | Texto |
| X | Trocar cor principal e secundária |
| [ e ] | Diminuir e aumentar o pincel |
| F | Espelhar na horizontal |
| P | Pixel perfect |
| N | Minimapa |
| Ctrl+Z e Ctrl+Y | Desfazer e refazer |
| Ctrl+C, Ctrl+X e Ctrl+V | Copiar, recortar e colar seleção |
| Ctrl+S | Salvar projeto |
| Setas esquerda e direita | Frame anterior e próximo |
| Espaço + arrastar | Mover a vista |

## Novidades

Últimas atualizações do Pixel Studio:

- **Menu ✨ Assistente novo**: juntou os recursos automáticos num lugar só
- **Montar personagem**: monte um personagem escolhendo corpo, pele, cabelo, roupa e cores, ou sorteie um. Ele nasce em camadas separadas
- **Animação em um toque**: andar, pular e piscar criados automaticamente a partir do seu desenho
- **Desenhe passo a passo**: 7 guias para seguir o traço, gato, casa, árvore, personagem, peixe, flor e carro
- **Guia seu**: crie um guia do seu próprio desenho, salve em arquivo e compartilhe
- **Foto com prévia**: agora você vê o resultado e escolhe o tamanho da tela antes de aplicar
- **Sombra em camada separada**: com controle de força, sem alterar o desenho original
- **Forma mágica com triângulo**: e botão para voltar ao seu traço original
- **Janelas próprias**: renomear, limpar e excluir agora usam janelas do próprio editor, que funcionam em qualquer visualizador

<details>
<summary>Ver capturas de tela</summary>

![Pixel Studio no celular](Screenshot_20260909-123108.jpg)
![Captura 1](Screenshot_20260909-123249.jpg)
![Captura 2](Screenshot_20260909-123255.jpg)
![Captura 3](Screenshot_20260909-123258.jpg)
![Captura 4](Screenshot_20260909-123303.jpg)
![Captura 5](Screenshot_20260909-123307.jpg)
![Captura 6](Screenshot_20260909-123314.jpg)
![Captura 7](Screenshot_20260909-123325.jpg)

</details>

## Como o projeto é feito

HTML, CSS e JavaScript puros, sem framework e sem etapa de build. O editor inteiro fica em um único arquivo, o `Index.html`, usando Canvas para o desenho e IndexedDB para guardar os projetos no navegador.

## Status

Em desenvolvimento ativo e já utilizável no navegador. Ideias e relatos de erro são bem-vindos nas [issues](https://github.com/jwalmirdejesus-netizen/Pixel-Studio/issues).

## Autor

Feito por **Keyson Julião**

- GitHub: [@jwalmirdejesus-netizen](https://github.com/jwalmirdejesus-netizen)
- LinkedIn: [Keyson Julião](https://www.linkedin.com/in/keyson-julião-78ba7b431)

## Licença

[MIT](LICENSE). Pode usar, estudar e modificar.