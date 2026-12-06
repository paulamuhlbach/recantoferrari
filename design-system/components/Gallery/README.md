# Gallery

Fotos de um lugar do condomínio (salão de festas, quiosque, quadra de esportes), com visualizador em tela cheia (06/12/2026, pedido da Paula).

**Props:** `items` (`[{ src, alt, caption }]`), `variant` = `"grid"` (padrão, miniaturas) | `"cover"` (a primeira foto grande, 16:9, com o botão "Ver as N fotos"), `label` (nome do conjunto para leitores de tela, ex.: "Fotos do Quiosque"), `empty` (texto quando não há fotos; sem ele, não mostra nada).

- Use `cover` no alto do card de um espaço e `grid` onde a pessoa quer ver todas as fotos (a tela de reservar, a gestão das fotos).
- Clicar numa foto abre o visualizador: a foto inteira (sem cortar), a legenda, "2 de 5", as setas e o botão "Fechar". No teclado: Esc fecha, ← e → passam. No celular, as setas ficam embaixo, ao alcance do polegar.
- Miniaturas em 4:3, cortadas para preencher (`object-fit: cover`), com a borda `outline-variant` e o fundo `surface-container`; duas colunas no celular. Sem rolagem horizontal.
- Legenda curta (até 120 caracteres), dizendo o que a foto mostra ("Churrasqueira", "Cozinha de apoio"). Sem legenda, o texto alternativo fica vazio: a foto é decorativa e o nome do espaço já está no card.
- O componente não carrega as fotos: quem usa passa o `src` (no site, o endereço local do arquivo baixado com o login).
