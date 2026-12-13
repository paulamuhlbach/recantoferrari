Sistema visual do site do **Condomínio Recanto Ferrari**. As cores, as fontes e o logotipo vêm do arquivo de identidade (Figma). A estrutura de papéis de cor, a escala tipográfica, os estados e os componentes seguem o **Material Design 3**, adaptados à marca: cantos quase retos (como as casas do logo), tons terrosos e texto maior para leitura confortável de moradores de todas as idades.

## Voz e conteúdo

O site fala com vizinhos. O tom é cordial, direto e prático.

- Escreva em português do Brasil, na segunda pessoa informal ("você"), sem gírias.
- Use frase comum (sentence case) em títulos e botões: "Reservar horário", nunca "Reservar Horário".
- Botões começam com verbo e dizem o que acontece: "Baixar boleto", "Confirmar presença", "Cancelar reserva".
- Avisos trazem o essencial primeiro: o que, quando, onde. Exemplo: "Limpeza da caixa d'água · Sábado, 3 de outubro · 8h às 12h".
- Datas no formato brasileiro: `14/11/2026`, ou por extenso em títulos ("14 de novembro"). Horas como `19h30`. Valores como `R$ 1.284,50`.
- Mensagens de erro dizem o que houve e como resolver: "Falta o domínio. Exemplo: maria@email.com". Sem "Ops!" e sem pedidos de desculpa.
- Sem emoji e sem pontos de exclamação em comunicados oficiais.
- Maiúsculas espaçadas só em sobretítulos (`eyebrow`, `overline`) e rótulos de campo. Nunca em frases inteiras.

## Cor

A paleta Terracota é a identidade. Azul, verde, amarelo, vermelho e roxo têm funções.

- Fundo da página: `surface`, **branco** (`#FFFFFF`, decisão da Paula em 06/12/2026; antes, o papel `#FAF7F2`, que continua no token `paper`). Cards e blocos brancos levam sempre a borda `outline-variant`, para não sumirem no fundo. Texto: `on-surface`; texto secundário: `on-surface-variant`.
- Ação principal: `primary` (terracota escura) com `on-primary`. Use um único botão `filled` por área da tela.
- `accent` (terracota média) é a cor da palavra CONDOMÍNIO e dos telhados laterais. Use em sobretítulos, ícones e detalhes. Não use em texto corrido (contraste 3.3:1).
- `surface-container` é o fundo dos cards preenchidos e das caixas de dados dentro dos cards (ex.: "Taxa por reserva"): desde 06/12/2026 (decisão da Paula), o bege antigo do fundo (`#FAF7F2`, token `paper`), sempre com a borda `outline-variant`, porque fica perto do branco; antes, a areia `#EBE7E3` (que continua no token `sand`). `surface-container-high` para faixas de seção e menus.
- **Destaque leve** (01/11/2026): `surface-highlight` (`#F1F7FB`, azul bem claro) com a borda `outline-highlight` (`blue-5`), no `Card` `variant="highlight"`. Uso: o aviso fixado. Texto `on-surface` (contraste acima de 13:1).
- `secondary` (azul) para links, informação e ações secundárias. Links em texto corrido usam `link` com sublinhado.
- `tertiary` (roxo) para eventos, assembleias, campos destacados pela administração e a situação "Adiado" de serviços.
- **Azul profundo como acento de apoio.** A Terracota continua sendo a identidade (ação principal, item ativo, logo); os azuis escuros equilibram os tons quentes em poucas áreas por tela: o `Hero` (foto com véu `hero-overlay`, azul `blue-1`), o rodapé (`surface-deep`, `blue-2`), os ícones de listas informativas (`ListItem` com `tone="secondary"`), o círculo do ícone de serviço (`Card` com `icon`), o item aberto em listas (`ListItem` com `selected`), a resposta do síndico e links. Sobre `surface-deep` use `on-surface-deep` e `on-surface-deep-variant`. Um fio `accent` de 4px separa o azul do resto da página.
- Não pinte cards, botões principais ou o cabeçalho de azul: o azul é fundo de faixa ou detalhe, nunca a cor dominante.
- Estados: `success` (verde), `warning` (amarelo, também para condições que podem mudar, como "Se chover, remarcamos"), `error` (vermelho). Cada um tem `-container` e `on-…-container`. Sempre acompanhe a cor com ícone ou palavra ("Pago", "Pendente", "Atrasado"): nunca comunique só pela cor.
- As primitivas `terracotta-1…5`, `blue-1…5` etc. repetem os swatches do arquivo (1 = mais escuro). Componentes usam os papéis, não as primitivas.
- Tema escuro: todos os papéis têm valor escuro. Os valores escuros de `surface`, `warning-container` e dos `field-*` foram derivados (não estão no arquivo) e estão marcados nas notas.

## Tipografia

Três famílias do arquivo, cada uma com um papel:

- **Radio Canada Big** (`display`): o nome da marca, títulos de página, seção e card. SemiBold (600) em títulos.
- **Outfit** (`body`): todo o texto de interface e leitura: parágrafos, botões, campos, listas, rótulos.
- **Raleway** (`accent`): só a tagline CONDOMÍNIO e sobretítulos (`eyebrow`), em maiúsculas SemiBold espaçadas.

Escala (Material 3): `display-*` para hero; `headline-large` para o título da página (h1), `headline-medium` para seções (h2), `headline-small` para blocos e diálogos (h3); `title-*` para cards e listas; `body-large` (18px) para avisos e páginas de leitura; `body-medium` (16px) para interface; `label-*` para botões e badges. Limite texto corrido a `reading-max` (720px). Use `text-wrap: balance` em títulos.

## Espaço, forma e elevação

- Grade de 4px: `space-1` (4) até `space-9` (96). Padding de card `space-5`; gap entre cards `space-5`; entre seções `space-7` no celular e `space-8` no desktop. Margem lateral mínima `space-4`.
- Cantos: `radius-xs` (3px, do arquivo) em campos e cards; `radius-md` em diálogos; `radius-full` em botões, chips, badges e switches (pílula do Material).
- Elevação: `elevation-1` é a sombra do card do arquivo. Use `elevation-2` para hover e menus e `elevation-3` para diálogos. Cards `filled` e `outlined` não têm sombra.
- Estados de interação: uma camada na cor do conteúdo com `state-hover` (8%), `state-focus` (10%) e `state-pressed` (12%). Desabilitado: conteúdo a `opacity-disabled` (38%).
- Foco do teclado: contorno sólido de 2px em `focus-ring`, afastado 2px. Nunca remova.
- Alvos de toque têm no mínimo `control-height` (44px).
- Layout: conteúdo até `content-max` (1200px). Uma coluna abaixo de `bp-medium` (600px), duas até `bp-expanded` (840px), três acima. O cabeçalho mostra os links a partir de `bp-expanded`; abaixo disso, botão de menu.
- **Sem rolagem horizontal por causa de texto ou de elementos pequenos (24/10/2026, pedido da Paula).** As abas (`Tabs`) quebram linha quando não cabem. Textos quebram linha e grupos de botões, chips e badges ficam em flex com `flex-wrap: wrap` e `gap`. Rolagem horizontal só dentro de cards, e só quando não houver outro jeito. Sempre pense primeiro no celular: tabelas viram blocos empilhados abaixo de 600px (`DataTable`).

## Logotipo

- Três casas (telhado terracota, base clara) mais o nome em Radio Canada Big e a tagline CONDOMÍNIO em Raleway.
- Versões: `vertical` (padrão, capas e rodapé), `horizontal` (cabeçalho do site) e `simbolo` (favicon, avatar, espaços pequenos).
- Sobre fundo escuro use os arquivos `-dark` ou o componente `Logo`, que troca a cor do nome sozinho no tema escuro.
- Sobre azul profundo (`surface-deep`, `blue-1`: lateral do login, rodapé) use `Logo` com `tone="deep"`: nome em `on-surface-deep` e CONDOMÍNIO em `primary-container`, porque o `accent` não tem contraste no azul. Os telhados e a base não mudam.
- Deixe ao redor do logo um respiro mínimo igual à altura de uma casa. Não recolora os telhados, não gire, não aplique sombra e não coloque sobre fotos sem uma faixa de `surface` por trás.
- A casa central é sempre a mais escura (`terracotta-1`); as laterais usam `terracotta-2`.

## Iconografia

- Ícones do **Material Icons** (preenchidos, grade de 24px), pelo componente `Icon`. Os SVGs em `assets/Icons` são os mesmos desenhos, na cor `ink`.
- Tamanhos: 24px em listas e barras, 20px dentro de botões e campos, 18px em chips, 14px em badges.
- Ícones herdam a cor do texto ao lado. Ícone sozinho precisa de rótulo (`label` no `IconButton`).
- Sempre os desenhos oficiais (pacote `@material-design-icons/svg`, estilo filled). Nunca redesenhe um ícone à mão.
- Água: `water_drop` (leitura do hidrômetro, conta de água), `photo_camera` (foto), `calculate` (cálculo da gestão).
- Pets: `pets` (cadastro de pets da casa, em Minha casa).
- Histórico: `history` (registro de atividades de uma pessoa e a tela Registro de atividades).
- Senha: `key` ("Trocar a senha" no menu da conta). `lock` fica para sigilo (termo de confidencialidade, denúncias).
- Datas: `calendar_month` (campos de data e mês) e `schedule` (campo de hora), 01/11/2026.
- Avisos pelo WhatsApp: `content_copy` no botão "Copiar o texto" do diálogo "Enviar pelo WhatsApp" (13/12/2026).
- Ouvidoria: `campaign` (megafone) no card "Ouvidoria" da aba Para gestão (01/11/2026); `help` abre o "Como funciona".
- Ícones de serviço (`Icon.servicos`): `grass`, `pest_control`, `plumbing`, `cleaning_services` e `event` (genérico). Quem cadastra o serviço escolhe o ícone numa lista; nada fica fixo no código.

## Formulários: obrigatório e opcional

- **Campo obrigatório tem fundo colorido; campo opcional, fundo branco** (pedido da Paula, 24/10/2026). Vale para `TextField` e `FileUpload`: passe `required` nos obrigatórios (fundo `field-fill`); sem `required`, o fundo é `field-optional-fill` (branco), com a mesma borda.
- Quando a tela tem os dois tipos, o rótulo do opcional termina em "(opcional)", para não depender só da cor.
- `status` continua mandando no fundo: `error` (vermelho), `success` (verde), `highlight` (roxo, valor pré-preenchido que pode mudar) e `disabled` (cinza).
- Os formulários usam `noValidate` e mostram os próprios erros no campo; o `required` também avisa o leitor de tela.
- **Datas, meses e horas** usam `DateField`, `MonthField` e `TimeField` (01/11/2026, pedido da Paula), nunca os seletores do navegador (`type="date|month|time"`), que não seguem o DS e mudam de navegador para navegador. O painel segue o `Calendar` (terracota, raio 3 px); no celular, abre embaixo, como diálogo.
- **Listas longas ou que crescem** (ex.: categorias da Ouvidoria, cadastradas pela gestão) usam o `Select` (01/11/2026), com a mesma regra de fundo. A lista aberta é do DS (não a do navegador), no mesmo padrão dos painéis de data. Chips e `RadioGroup` ficam para poucas opções fixas.
- **Dicas nos campos**: texto curto no `helper`, sempre visível embaixo do campo (funciona no celular, sem depender do mouse). Ex.: o que é cada tipo de demanda, o que muda com e sem identificação, o que o morador vê da resposta.

## Lista e detalhe (uma coluna)

- Telas de lista com detalhe (ex.: Ouvidoria da gestão, Denúncias, Minhas demandas) ficam **em uma coluna** (pedido da Paula, 24/10/2026): filtros em cima, a lista (`ListItem`) na largura toda e, ao abrir um item, o detalhe no lugar da lista, com `Button` `text` `icon="chevron_left"` "Voltar para …" acima. Os filtros escolhidos continuam ao voltar.
- **Filtros diferentes, visuais diferentes** (01/11/2026): o tipo em `Chip` `filter`; a categoria num `Select` (as categorias crescem); a **situação em abas secundárias** (`Tabs` `variant="secondary"`) logo acima da lista, com a contagem de cada uma, **na cor do selo da situação** (`tone` no item da aba, pedido da Paula, 01/11/2026). As contagens respeitam o tipo e a categoria escolhidos. Demandas e Denúncias usam o mesmo padrão.
- Nada de painel lateral vazio esperando a escolha. O `selected` do `ListItem` fica para listas em diálogos ou menus.
- Na lista do morador, o selo `Badge` `success` "Resposta nova" aparece acima da situação até ele abrir a demanda.

## Alertas

- **Todo `Alert` tem o X** (pedido da Paula, 01/11/2026). Fechado, some até a pessoa abrir a tela de novo.
- Sem X (`dismissible={false}`): **erros** ("Não foi possível…", que somem quando a pessoa corrige ou recarrega) e **listas vazias** ("Nenhum aviso no mural"), que são o conteúdo da tela.
- Quando a tela precisa lembrar que foi fechado (ex.: "Sua demanda foi respondida"), use `onClose` e guarde no backend.
- **Aviso do portal inteiro** (ex.: "Ambiente de testes", 01/11/2026): `Banner`, uma faixa na largura toda acima do cabeçalho, em todas as telas, sem X.

## Ação em andamento

- Enquanto o portal salva ou envia algo, o botão que disparou a ação fica com `loading` (01/11/2026, pedido da Paula): círculo girando no lugar do ícone e o texto no gerúndio ("Salvando…", "Encaminhando…"). Os outros botões da área ficam só `disabled`.
- Os e-mails automáticos saem depois que a ação é gravada, sem a tela esperar o servidor de e-mail; por isso a espera costuma ser curta.

## Ajuda de contexto ("Como funciona")

- Botão `Button` `text` `icon="help"` "Como funciona" ao lado do título da página, que abre um `Dialog` com `icon="help"` e o botão "Entendi" (01/11/2026, Ouvidoria do morador e da gestão). A ajuda não ocupa espaço na página e está sempre à mão.
- O texto vem das configurações (`ajuda.*`) e a gestão pode editá-lo. Formato simples: `## ` para títulos, `- ` para itens, linha em branco entre parágrafos.
- Avisos de segurança (ex.: "A ouvidoria não é canal de emergência") continuam visíveis na página.
- Para campos, use a dica no `helper` (ver Formulários).

## Coleta de lixo

- Cada tipo de coleta tem ícone e cor próprios, para não confundir: **orgânico** `compost` em círculo verde (`ListItem` `tone="success"`), **reciclável** `recycling` em azul (`secondary`). O dia aparece em destaque (`headline`) e o horário abaixo.
- Ao lado de cada tipo, `IconButton` `help` ("O que é orgânico?") abre um `Dialog` com a lista do que vai naquele tipo.
- Abaixo, o bloco **"Não pode ir para a lixeira"** (`block` em círculo vermelho, `tone="error"`): a lista dos itens (óleo de cozinha, eletrodomésticos, pilhas…) e onde levar, com o endereço do ecoponto (`location_on`) e um link "Ver no mapa" (abre em outra aba). Logo abaixo do endereço, os horários e avisos do próprio ecoponto (ex.: o que ele não recebe), em texto, separados da orientação da lista; depois, o mapa do Google Maps incorporado (`MapEmbed`, 220 px de altura), que quem edita pode tirar ("Mostrar o mapa no Início").
- Em telas largas, a coleta ocupa duas colunas: à esquerda, os tipos de coleta e, logo abaixo, o "Não pode ir para a lixeira" (lista e orientação); à direita, só o ecoponto, num cartão próprio (endereço, horários e avisos, "Ver no mapa" e o mapa). No celular, uma coluna, na mesma ordem.
- Tudo editável por quem edita conteúdo ("Editar dias"). Até a primeira edição, aparece o conteúdo sugerido.

## Dados pessoais nas telas

- Nome, casa, contato, moradores, valores e serviços contratados só aparecem para quem tem permissão (a gestão, e o próprio morador para a sua casa). O administrador do site e a administradora do condomínio, sem o termo de confidencialidade assinado, veem só a situação de cada item (sem denúncias e sem aprovar moradores); com o termo, veem tudo, como o síndico.
- Quando a tela precisa mostrar um contato para quem não tem essa permissão, o e-mail aparece mascarado: `pa•••@gmail.com`.
- Explique a restrição com um `Alert` `info` no topo da tela ("Você vê só a situação de cada casa"), em vez de esconder colunas sem aviso. Se a restrição sai com o termo de confidencialidade, o `Alert` leva à tela do termo (`Button` `text` com `icon="lock"`).
- **Termo de confidencialidade** (administrador do site e administradora do condomínio; o síndico e, desde 28/10/2026, o presidente do conselho não assinam): página de leitura com o texto num quadro (`reading-max`, `surface-container-lowest`), `Checkbox` "Li o termo e aceito as condições", `TextField` "Assinatura: seu nome completo" e `Button` `filled` "Assinar termo". Enquanto não assina, um `Alert` `warning` no Início pede a assinatura; depois, `Alert` `success` com a data. Item "Termo de confidencialidade" (`lock`) no menu da conta. Na tela do contrato de administração, cada pessoa da administradora mostra "termo assinado" ou "falta assinar o termo" abaixo do `Badge` de acesso. O nome digitado precisa ser igual ao do cadastro (sem diferença de acento ou maiúsculas); se não for, o `TextField` fica em `status="error"` com o nome esperado no `helper`. Se o texto do termo mudar, um `Alert` `warning` "O texto do termo mudou" pede nova assinatura.
- Status de cadastro: `Badge` `success` "Cadastrada", `info` "Convite enviado", `error` "Convite vencido", `neutral` "Sem convite", `warning` "Aguardando aprovação". O perfil principal da casa leva o `Badge` `primary` "Principal".

## Navegação e links externos

- Cabeçalho (`TopAppBar`) com até 6 destinos. No portal do morador: Início, Ouvidoria, Avisos, Serviços, Documentos. No celular, o botão de menu abre a gaveta (`NavigationDrawer`) com os mesmos destinos.
- A conta da pessoa logada fica à direita do cabeçalho: o `IconButton` `person` abre um `Menu` com o nome, os itens do perfil (ex.: "Minha casa", "Leitura do hidrômetro", "Unidades", "Pessoas", "Leituras das casas", "Gestão dos serviços", "Registro de atividades") e "Sair do portal".
- Apps contratados pelo condomínio, como o **Condfy** (`https://web.condfy.com.br/login`) e a **Auxiliadora Predial** (`https://portal.auxiliadorapredial.com.br/Login.aspx`), ficam num botão "Apps" à direita do cabeçalho, que abre um `Menu`. Os itens usam `external`: abrem em nova aba, mostram o ícone `open_in_new` e avisam leitores de tela "(abre em outra aba)".
- Rodapé (`Footer`) em todas as páginas, com termos de uso e política de privacidade. Por padrão em azul profundo.
- Itens de todos no menu da conta, depois dos itens do perfil: "Meu registro" (`history`), "Trocar a senha" (`key`) e "Sair do portal" (`logout`).
- Página inicial pós-login: `Hero` com a foto do condomínio (`assets/Fotos`) e a saudação ("Olá, Ana"), logo abaixo do cabeçalho.

## E-mails automáticos

- Mesmo desenho do portal: fundo `surface-container`, cartão branco com cantos `radius-xs`, cabeçalho com o logo horizontal e fio `accent` de 4px, corpo em `body-medium` (a saudação em `body-large`), botão em pílula `primary` "Abrir no portal" e rodapé em `surface-deep` com `on-surface-deep-variant`. Máximo de 600px de largura; no celular, o texto quebra linha (nunca rolagem horizontal; links longos com `overflow-wrap: anywhere`).
- O logo vai como **imagem PNG dentro do e-mail** (2x, exibida com 280px), gerada do `recanto-ferrari-horizontal.svg`, com `alt="Condomínio Recanto Ferrari"`. Assim aparece em qualquer leitor de e-mail, sem depender da fonte da marca nem do site publicado.
- Fontes: Outfit e Radio Canada Big pelo Google Fonts. Leitores que não carregam fontes externas (Gmail, Outlook no Windows) mostram Arial, a alternativa mais próxima; por isso nada importante depende da fonte (o nome da marca está no logo em imagem).
- Os textos vêm das configurações; a última linha curta (a assinatura) vai para o rodapé.

## Trocar a senha (Minha conta)

- Abre num `Dialog` com o ícone `key`, a partir do item "Trocar a senha" do menu da conta (e da gaveta no celular).
- Campos `TextField` `type="password"`: "Senha atual", "Senha nova" (helper "Pelo menos 8 caracteres.") e "Repita a senha nova". Erros no próprio campo (`status="error"`): senha atual em branco, senha nova curta ou igual à atual, as duas senhas diferentes. Senha atual errada: `Alert` `error` no topo do diálogo.
- Abaixo dos campos, `Button` `text` com `icon="mail"` "Esqueci a senha atual": manda o link de senha nova para o e-mail da pessoa.
- `Alert` `info` "Este aparelho continua conectado" quando a troca encerra as outras sessões (configuração). Ações: `outlined` "Cancelar" e `filled` com `icon="check"` "Trocar a senha".
- Depois: `Alert` `success` "Senha trocada" (com o e-mail de login e o aviso enviado por e-mail) e `filled` "Fechar".
- Quem entra só com a conta Google não tem senha atual: o diálogo explica e oferece `filled` com `icon="mail"` "Mandar o link"; `Alert` `info` com o e-mail e a validade do link.

## Reenviar ou cancelar um convite não aceito

- Enquanto o convite não foi aceito, "Reenviar convite" (Unidades) e o `IconButton` `mail` "Reenviar o link" (Contrato de administração) abrem um `Dialog` com o e-mail do convite num `TextField` editável, para corrigir um e-mail cadastrado errado.
- Texto curto acima do campo: o convite ainda não foi aceito; confira o e-mail. O `helper` diz que o link anterior deixa de valer.
- E-mail alterado: o campo fica em `status="highlight"` (roxo, campo destacado) e o `helper` diz para onde vai o link e que o enviado ao e-mail anterior deixa de valer.
- O administrador do site sem o termo de confidencialidade não vê o e-mail: o campo vem vazio, com o e-mail mascarado no `placeholder` e no `helper` ("Em branco, vai de novo para pa•••@gmail.com").
- **Cancelar convite** (24/10/2026): ao lado de "Reenviar convite", `Button` `text` com `icon="close"` "Cancelar convite" (no Contrato de administração, `IconButton` `close` `danger` "Cancelar o convite de …", no lugar do `block` de encerrar o acesso). Confirma num `Dialog` com ícone `close`: o texto diz para qual e-mail foi o link e que ele deixa de valer; ações `outlined` "Voltar" e `danger` "Cancelar convite". Depois, `Alert` `success` "Convite da Casa 43 cancelado".

## Minha casa

- Moradores da casa num `DataTable` no tamanho padrão: nome e e-mail, vínculo com o `Badge` `primary` "Principal", parentesco com o perfil principal e situação (`Badge` `success` "Ativo", `warning` "Aguardando aprovação", `info` "Aguardando criar o acesso").
- O parentesco tem uma lista de sugestões vinda das configurações e aceita texto livre: use `TextField` com `list` (datalist): o `Select` não aceita texto livre.
- Pets em cartões com foto (miniatura 96px, `radius-xs`; sem foto, o ícone `pets` sobre `surface-container-high`), nome, espécie · raça · porte, cor, sinais e observações. Cadastro e edição num `Dialog` com `FileUpload`.

## Ex-moradores e registro de atividades

- Quem sai da casa fica **inativo**: não entra mais no portal, mas o cadastro e o histórico ficam guardados. Na casa vista pela gestão, abaixo dos moradores, um `DataTable` "Ex-moradores": nome e e-mail, vínculo (com `Badge` `neutral` "Foi principal"), período (entrada a saída), motivo da saída com quem registrou, e a situação hoje (`Badge` `neutral` "Inativo", ou "Ativo" com a casa onde mora hoje, se voltou).
- O registro de atividades de uma pessoa abre num `Dialog` com o ícone `history`: a situação (`Badge`), as moradias (`ListItem` com `home`, período no `overline`) e as atividades (`ListItem` com data e hora no `overline`, a descrição no `headline` e "Feito por …" · IP no `supporting`), com "Carregar mais antigas" (`Button` `text`).
- Quem abre: a pessoa (item "Meu registro" no menu da conta), o perfil principal para os moradores da casa (ação `history` na tabela de Minha casa) e, na tela "Registro de atividades" e nas tabelas da casa, o síndico, o subsíndico, o presidente do conselho, a administradora e o administrador do site com o termo assinado.
- Os demais membros do conselho (e o administrador do site antes de assinar o termo) veem o registro sem identificar as pessoas: no lugar do nome, um código (`Pessoa 3fa2c1d0`), sem casa, e-mail ou IP. Explique com um `Alert` `info` no topo da tela.

## Pessoas

- Tela "Pessoas" (menu da conta da gestão e do administrador do site, ícone `person`): todos que têm ou já tiveram cadastro, inclusive quem saiu. `TextField` "Buscar" com `leadingIcon="search"` (nome, e-mail ou casa), dois grupos de `Chip` `filter` (situação, com a contagem entre parênteses; papel) e um `DataTable` no tamanho padrão.
- Colunas: pessoa (nome e e-mail), casa (`Badge` `primary` "Principal"; vínculo · parentesco abaixo; sem casa, o vínculo, ex.: "Administradora do condomínio"), papel (`Badge` `primary` para o síndico, `info` para os outros cargos e para "Administrador do site", com "Termo assinado em …" ou "Termo de confidencialidade não assinado" abaixo) e situação (`Badge` `success` "Ativo", `warning` "Aguardando aprovação", `info` "Aguardando criar o acesso", `error` "Bloqueado", `neutral` "Inativo", com a data e "Entra com Google" abaixo).
- Ações só com ícone: `history` (ver o registro), `edit` (mudar os papéis: `Dialog` com `RadioGroup` dos cargos e `Checkbox` "Administrador do site"; `Alert` `info` quando a pessoa precisa assinar o termo ou quando o presidente do conselho anterior volta a ser membro), `block` `danger` (bloquear, com `Dialog` de confirmação) e `check_circle` (desbloquear).
- Administrador do site sem o termo: código no lugar do nome (`Pessoa a4e1b9c7`) e e-mail mascarado, com o `Alert` `info` que leva ao termo.

## Serviços com adesão

- Cada serviço aparece num card com o ícone do tipo em círculo azul, a situação da casa (`Badge`: "Adesão aberta", "Casa inscrita", "Encerrado") e, quando for o caso, as condições:
  - depende do tempo: `Badge` `warning` com `icon="cloud"`, "Se chover, remarcamos";
  - adiado: `Badge` `tertiary` com `icon="event"`, "Adiado", mais um `Alert` `warning` com a nova data.
- Dados do serviço em quadros curtos: data, prazo para responder, valor por casa e mês do boleto.
- Uma ação por card: "Quero … na Casa 14" (`filled`, depois de marcar a autorização) ou "Cancelar adesão" (`outlined`, com `Dialog`).
- Quem não quer o serviço não precisa responder; diga isso no card.
- Sempre "oferta de serviço" (nunca "chamada", que fica para as reuniões do condomínio).
- Para quem gerencia (padrão: o síndico), a página tem `Tabs`: "Ofertas" (o que o morador vê), "Gestão das ofertas" (`Switch` do e-mail a cada adesão, `Button` "Abrir oferta" e um `DataTable` com as casas inscritas e as ações `edit` (editar), `event` (adiar ou informar a nova data) e `download` (adesões e exportação), só com ícone) e "Tipos de serviço". Abrir uma oferta mostra o detalhe no lugar da tabela, com "Voltar".
- Exportação numa seção própria, separada dos dados da oferta: um `Card` por lista (para o boleto e para o prestador), cada um com três botões, Excel, PDF e CSV, em flex com `flex-wrap`.

## Leitura do hidrômetro

- Todo mês, cada casa envia uma foto do hidrômetro e o número da leitura até o dia definido pela gestão (padrão sugerido: dia 10, nas configurações). O valor da água entra no boleto do mês seguinte.
- Foto com `FileUpload` (`capture="environment"`, abre a câmera no celular). Leitura com `TextField` `suffix="m³"` e `inputMode="decimal"`.
- Mostre ao lado a leitura do mês anterior e o consumo calculado em quadros curtos (como os dados de serviço). Leitura menor que a anterior: `TextField` `error` com o motivo e como corrigir.
- Situação do mês em `Badge`: `info` "Envie até 10/10", `success` "Leitura enviada", `warning` "Prazo encerrado" (ou "Enviada com atraso"), `warning` com `icon="photo_camera"` "Nova foto pedida" (31/10/2026), `neutral` "Conferida" (na visão da gestão), `error` "Consumo fora do padrão". Na gestão, "Falta enviar" em `neutral`.
- Depois de enviar: `Alert` `success` dizendo que o síndico foi avisado e que um e-mail de confirmação foi para a pessoa.
- Leituras, fotos e valores são dados da casa: o administrador do site sem o termo de confidencialidade vê só quantas casas enviaram.

## Reservas do salão de festas

- Calendário com o `Calendar`: dias reservados ou bloqueados em `unavailable` (riscados), e `marked` com `warning` (pedido na fila), `primary` (da casa de quem vê) e `error` (bloqueado, com o motivo no `label`). Sempre com `legend`. O calendário nunca diz qual casa pediu ou reservou.
- Ao escolher um dia, um `Card` ao lado do calendário (no celular, embaixo) com o dia por extenso ("Sábado, 21/11/2026"), um `Badge` "Livre" (`success`) ou "2 pedidos" (`warning`), um `Alert` `warning` quando já há fila ("Você pode pedir também. A gestão confirma pela ordem de chegada."), observação opcional (`TextField` branco) e o `Checkbox` das regras e da limpeza antes do `Button` "Pedir a reserva". Sem dia escolhido, o card mostra o espaço (taxa e capacidade em quadros curtos), nunca um painel vazio.
- Situação em `Badge`: `warning` com `icon="schedule"` "Aguardando aprovação", `success` "Confirmada", `neutral` "Realizada", "Não atendido" e "Cancelada", `error` "Recusada". Nas listas, o `Badge` vai junto do dia (no título do `ListItem`) e só o `IconButton` de cancelar fica à direita, para o texto não ficar espremido no celular.
- Gestão: cada dia com pedidos é um `Card` com a fila numerada (círculo com "1º" em `primary-container`, os seguintes em `secondary-container`), a casa, quem pediu e quando, a observação e o histórico da casa ("Reservou 2 vezes nos últimos 6 meses: 21/11, 17/10", com `Badge` `warning` a partir de 2 vezes). Ações só com ícone: `check` `tonal` (confirmar) e `close` (recusar). Fora da ordem de chegada, o `Dialog` pede o motivo (`Alert` `warning`).
- Dia bloqueado e casa suspensa: ícone `block` (`ListItem` `tone="error"`; na tabela, `Badge` `tertiary` "Bloqueado"). Encerrar a suspensão: `check_circle`.
- A reserva fica **dentro de Serviços** (pedido da Paula, 09/11/2026): na página Serviços, uma seção "Reserva do salão" antes das ofertas, com um `Card` "Salão de festas" (ícone `calendar_month`, eyebrow "Áreas comuns"; `Badge` `success` "Reserva confirmada", `warning` "Pedido na fila" ou `error` "Suspensa até…"; a próxima reserva ou o pedido da casa por extenso; quadros curtos com a taxa e "Por dia, da casa"; `Button` "Ver dias livres e reservar" e, para quem aprova, `Button` `outlined` "Gestão das reservas (3 pedidos)"). Nas telas de reserva, o item Serviços fica marcado no `TopAppBar` e há "Voltar para Serviços". Também pelos cards do Início; quem aprova tem "Gestão das reservas" no menu da conta. A navegação principal continua com cinco itens.
- **Fotos dos espaços e uso livre (06/12/2026, pedido da Paula):** cada espaço tem fotos (`Gallery`). No card do espaço em Serviços, a primeira foto em `variant="cover"` no alto, com "Ver as N fotos"; na tela de reservar, a `Gallery` em miniaturas. Espaços sem reserva (quiosque, quadra de esportes) aparecem na mesma seção, renomeada "Espaços do condomínio", com o `Badge` `info` "Uso livre" (sem ícone), o aviso (ex.: "Uso livre: quem chegar primeiro.") e as regras, sem botão de reservar. Quem cuida das fotos vê o botão "Fotos" (`Button` `outlined` `icon="photo_camera"`), que abre um `Dialog` com as miniaturas, a legenda de cada uma (`TextField` opcional), as setas `arrow_upward`/`arrow_downward` para a ordem e o `IconButton` `close` `danger` para tirar, e o `FileUpload` para enviar mais.

## Início por perfil

- O Início é feito de blocos: **avisos** (o último aviso do mural), **serviços** ("Precisa da sua resposta": um card por oferta de serviço que a casa não respondeu, o `Alert` de cada oferta adiada e o card da leitura do hidrômetro enquanto a casa não envia), **gestão** (atalhos da gestão), **para você** (Enviar demanda, Minhas demandas, Regras do condomínio) e **coleta de lixo**.
- **"Para você" é igual ao Início do morador comum** (pedido da Paula, 01/11/2026): nada de editar ou administrar ali. Publicar aviso, editar a coleta de lixo (card "Coleta de lixo", ícone `recycling`, que abre a página própria de edição) e os alertas da conta (termo de confidencialidade a assinar, contrato de administração vencendo, até quando vale o acesso da administradora) ficam em **"Para gestão"**. Sem abas (administrador do site sem cargo), o alerta do termo e o "Editar" da coleta continuam no Início.
- **Abas para quem tem cargo** (pedido da Paula, 01/11/2026): síndico, subsíndico, presidência, conselho, administradora do condomínio e administrador do site com plenos poderes veem `Tabs` com **"Para você"** (os blocos de morador, na ordem configurada, com os atalhos sob o título "Atalhos") e **"Para gestão"** (os atalhos da gestão, com a contagem do que chegou de novo na pílula da aba). Abre em "Para você" (configuração `inicio.aba_inicial_gestao`); a aba fica no endereço (`?aba=gestao`). Quem é só morador não tem abas.
- Na aba Para gestão, **um card só para a Ouvidoria** (ícone `campaign`), com um `Badge` `warning` somando as demandas novas e as denúncias não lidas ("4 novas"); as denúncias só entram para quem pode lê-las. Os outros atalhos: Publicar aviso (`notifications`), Leituras das casas (`water_drop`), Serviços com adesão (`event`), conforme o que a pessoa pode fazer.
- **Alerta de resposta** no topo de Para você (e do Início do morador): `Alert` `success` com `onClose`, "Sua demanda foi respondida" ou "2 demandas suas foram respondidas", e o botão "Ver minhas demandas". Some quando a pessoa abre a demanda ou fecha o alerta, e volta com uma resposta nova. Vale para denúncias com nome. Textos em `ouvidoria.alerta_resposta.*`.
- A ordem dos blocos de cada perfil (morador, síndico, gestão, administradora) fica nas configurações; nada fixo no código.
- A faixa com a foto (`Hero`) é compacta (pedido da Paula, 28/10/2026): 184 px no computador e 160 px no celular, para os avisos aparecerem logo.
- O **aviso fixado** usa o `Card` `variant="highlight"` (azul bem claro, `surface-highlight`), no Início e no mural (01/11/2026).
- Atalhos são `Card` `outlined` com `href`; os da gestão levam ícone e, quando há algo esperando, um `Badge` `warning` sem ícone.

## Componentes

Os componentes estão em `components/bundle.js` como `window.RecantoFerrari` (React 18) e usam `components/bundle.css`, que só lê tokens. Classes começam com `rf-`.
