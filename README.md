# 🎄 Sorteio de Confraternização — Condomínio Europa

Sorteio cinematográfico de prêmios para a confraternização de fim de ano dos funcionários do Condomínio Europa.

**Regra principal:** quem é sorteado sai da lista na hora e **não concorre mais** a nenhum outro prêmio.

## O show

- **Tambor 3D de nomes** girando em perspectiva, com desfoque de movimento e desaceleração de suspense.
- **Holofotes** que varrem o palco e aceleram durante o giro, com a câmera se aproximando.
- **Revelação de cinema:** faixas pretas (letterbox), flash de luz, cartão dourado entrando em 3D e explosão de partículas e confete em profundidade.
- **Trilha sintetizada:** whoosh na largada, tique a cada nome que passa e fanfarra na revelação. Tudo gerado no navegador, sem arquivos de áudio. Dá para desligar no botão **Som**.
- Fundo com luzes douradas (bokeh) que reagem ao movimento do mouse.

## Como usar

1. Abra o `index.html` no navegador (ou o link do GitHub Pages).
2. Em **Configurar**, cole os nomes dos participantes, **um por linha**.
3. (Opcional) Cole os prêmios, um por linha, **na ordem em que vão ser sorteados**.
4. Clique em **Carregar e começar**.
5. Clique em **SORTEAR** ou aperte a **barra de espaço**. A barra de espaço também fecha a revelação.

Para projetar na TV, use **Tela cheia**.

## Funcionalidades

- Cada pessoa sorteada é retirada da lista automaticamente.
- Fila de prêmios: o prêmio da vez aparece no topo do palco.
- **Ganhador ausente:** a pessoa continua fora do sorteio e o prêmio volta a ser sorteado.
- **Desfazer último:** em caso de engano, a pessoa volta a concorrer e o prêmio volta para a fila.
- Nomes repetidos na lista são removidos automaticamente.
- Sorteio justo com `crypto.getRandomValues`: todos têm exatamente a mesma chance. O ganhador é definido antes da animação, que serve só para dar suspense.
- O progresso fica salvo no navegador (`localStorage`). Se a página for recarregada sem querer, nada se perde.
- **Ganhadores:** lista completa, copiar o resultado (para o WhatsApp) e exportar em CSV (abre no Excel).
- Respeita a configuração de "reduzir movimento" do sistema.

## Publicar no GitHub Pages

Em **Settings → Pages**, escolha **Deploy from a branch**, a branch `main` e a pasta `/ (root)`.
O site fica em `https://victin7.github.io/sorteio-europa/`.

## Tecnologias

HTML, CSS (transformações 3D) e JavaScript puro (Canvas 2D com projeção em perspectiva e Web Audio API).
Tudo em um único arquivo, sem dependências nem build. Fontes: Cinzel e Manrope (Google Fonts).
