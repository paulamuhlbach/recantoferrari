# Icon

Ícone do Material Icons (preenchido, 24px) desenhado em SVG com a cor do texto.

**Props:** `name` (um de `Icon.names`), `size` (padrão 24), `label` (só quando o ícone aparece sozinho e tem significado).

- Nomes disponíveis: home, notifications, event, description, person, check, close, menu, add, info, warning, error, check_circle, arrow_forward, chevron_left, chevron_right, arrow_upward, arrow_downward, remove, search, download, local_parking, payments, settings, logout, edit, block, lock, visibility, visibility_off, mail, open_in_new, expand_more, cloud, grass, pest_control, plumbing, cleaning_services, link, person_add, person_remove, history, swap_horiz, group, water_drop, photo_camera, calculate, pets, key, compost, recycling, help, location_on, campaign, calendar_month, schedule, content_copy.
- Cadastro das casas: `group` (Minha casa, moradores da unidade), `person_add` (indicar morador), `person_remove` (remover morador ou cancelar a indicação), `swap_horiz` (passar o perfil principal), `link` (copiar link de convite), `mail` (enviar ou reenviar convite).
- Leitura do hidrômetro (10/10/2026): `water_drop` (conta de água, leitura do hidrômetro), `photo_camera` (tirar ou trocar a foto, padrão do `FileUpload`), `calculate` (cálculo da água pela gestão).
- Pets da casa (12/10/2026): `pets` (cadastro de pets em Minha casa).
- Histórico (18/10/2026): `history` (abrir o registro de atividades de uma pessoa, "Meu registro" no menu da conta e a tela Registro de atividades).
- Senha (24/10/2026): `key` ("Trocar a senha" no menu da conta e o diálogo de troca). Não use `lock` para senha: `lock` é sigilo (termo de confidencialidade, denúncias).
- Coleta de lixo (24/10/2026): `compost` (orgânico), `recycling` (reciclável), `block` (o que não pode ir para a lixeira) e `location_on` (endereço, ex.: ecoponto). `help` abre uma ajuda curta (ex.: "O que é orgânico?").
- Ouvidoria (01/11/2026): `campaign` (megafone) no card "Ouvidoria" da aba Para gestão do Início.
- Datas (01/11/2026): `calendar_month` (abre o calendário no `DateField` e no `MonthField`), `schedule` (lista de horários no `TimeField`). `event` continua para eventos e serviços.
- Avisos pelo WhatsApp (13/12/2026): `content_copy` no botão "Copiar o texto" do diálogo "Enviar pelo WhatsApp" (copia o aviso pronto para colar no WhatsApp). Não use `link` para isso: `link` é copiar um link de convite.
- `cloud` marca o que depende do tempo, como o badge "Se chover, remarcamos" dos serviços ao ar livre.
- `open_in_new` marca links que abrem outro site ou app em nova aba; `TopAppBar`, `ListItem`, `Menu` e `NavigationDrawer` já o colocam sozinhos com `external`.
- **Ícones de serviço** (`Icon.servicos`): `grass` (corte de grama), `pest_control` (desinsetização), `plumbing` (desentupimento), `cleaning_services` (limpeza em geral) e `event` (genérico). O síndico **escolhe** o ícone de cada serviço numa lista ao cadastrar o tipo de serviço ou abrir a oferta de serviço; o ícone nunca fica fixo no código. Para um serviço novo sem ícone adequado, use `event` e proponha um ícone novo ao DS.
- Sem `label`, o ícone é decorativo (`aria-hidden`).
- Para um ícone novo, copie o caminho oficial do Material Icons (pacote `@material-design-icons/svg`, estilo filled) em `PATHS` no bundle e um SVG em `assets/Icons`. Nunca redesenhe à mão.
