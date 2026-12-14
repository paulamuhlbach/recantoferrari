# Para publicar o portal

Lista do que precisa ser feito quando o portal sair da máquina de desenvolvimento e for para o ar. Vale para a primeira publicação; marque cada item quando estiver pronto. Os testes até agora rodaram com SQLite, o Gmail pessoal e o site em `localhost`, e nada disso vai para a produção.

Atualizada em 12/12/2026.

## 0. Roteiro até a produção (combinado em 31/10/2026)

A ordem definida pela Paula, com as sugestões aceitas para cada etapa.

1. [x] **Testar bem no computador da Paula** com os dados fictícios completos ([testes-locais.md](testes-locais.md)).
   - Cada problema vai para uma lista única (issue no GitHub ou planilha), com prioridade: **impede o uso** (corrigir antes de publicar), **atrapalha** (corrigir antes do passo 4) ou **ideia** (fica para depois).
   - Testar também num celular de verdade (`npm run dev -- --host`, na mesma rede).
2. [x] **Fazer os ajustes** da lista (os de "impede o uso" e "atrapalha"). Feitos até 06/12/2026 (reservas do salão, Ocorrências, fotos dos espaços, troca de e-mail, e-mail oficial do síndico, bibliotecas atualizadas).
3. [x] **Publicar a homologação** (no ar desde 01/11/2026, em `testes.recantoferrari.com.br`): um ambiente de testes no servidor, com os mesmos dados fictícios.
   - Dois ambientes, cada um com o seu banco e a sua pasta de arquivos: **homologação** (dados fictícios, para testar sempre) e **produção** (banco novo e vazio). Não se "limpa" a homologação para virar produção, porque fotos, anexos, e-mails e o registro de atividades deixariam restos.
   - Faixa **"Ambiente de testes"** em todas as telas da homologação, ligada por configuração.
   - E-mails da homologação vão **todos para uma caixa de testes** (os endereços `@example.com` não recebem nada, e os e-mails reais dos testadores ficam fora da base).
4. [ ] **Síndico e demais pessoas reais testam** na homologação, com os logins fictícios.
   - Roteiro curto por perfil (adaptado do `testes-locais.md`), formulário simples de retorno e prazo de cerca de duas semanas.
   - Reunião com o síndico e o conselho para fechar o [decisoes-gestao.md](decisoes-gestao.md) vendo o site funcionando.
   - Situação (12/12/2026): o síndico aprovou subir o portal como está (09/11/2026) e o conselho não se manifestou; a rodada de testes da gestão na homologação e a reunião ainda não foram registradas.
5. [ ] **Ajustes** depois do uso deles, testados primeiro na homologação.
6. [x] **Criar a produção**: banco novo e vazio (ver a seção 2), sem nada da homologação. A homologação continua no ar para os próximos testes. **No ar desde 06/12/2026, só para os testes da Paula** (`https://portal.recantoferrari.com.br`, com ela como síndica); falta limpar o banco antes dos dados reais (seção 8).
7. [ ] **Site valendo para uso real**: ~~backup automático ligado e uma restauração testada~~ (feitos em 06/12/2026), casas reais importadas de uma planilha, convites em pequenos grupos, comunicado aos moradores com um passo a passo curto e canal para dúvidas nas primeiras semanas, login do Google publicado (seções 2 a 8).
8. [ ] **Fase 4** (WhatsApp, apps externos configuráveis e botão "Pagar o condomínio"), testada primeiro na homologação.

**Adiantar durante os passos 1 e 2** (coisas que demoram e não dependem dos testes):
- [x] E-mail do condomínio no domínio `recantoferrari.com.br` (que a Paula já tem), com DKIM e DMARC no DNS (sem isso, os convites caem no spam). **Feito em 04/12/2026 com a Brevo** (ver a seção 4).
- [ ] **(trava a abertura)** Revisão jurídica do termo de confidencialidade, da política de privacidade e dos termos de uso, e a cláusula de proteção de dados no contrato com a Auxiliadora Predial.
- [x] Escolha da hospedagem: **VPS da Hostinger** (decisão da Paula, 01/11/2026). Ver a seção 1.

**Adiantar durante o passo 4** (para a Fase 4 começar sem espera):
- [ ] Escolher o provedor de WhatsApp, verificar a empresa na Meta e pedir a aprovação dos modelos de mensagem (leva semanas).

**Pendências curtas (12/12/2026)**:
- [ ] Conferir no navegador as telas de reserva do salão na homologação (fila de pedidos, dia bloqueado, casa suspensa).
- [ ] Levar à gestão as decisões em aberto de [decisoes-gestao.md](decisoes-gestao.md), incluindo a seção 12 (Ocorrências: salário mínimo de referência, prazo de recurso, dias até a carta e textos oficiais) e a taxa e o Anexo I do salão.

**A desenvolver para este roteiro**: ~~faixa "Ambiente de testes" e e-mails para a caixa de testes (passo 3)~~ feito em 01/11/2026 (`AMBIENTE=homologacao` e `EMAIL_CAIXA_TESTES`, ver a seção 3); importação das casas por planilha (passo 7); arquivos de publicação para o provedor escolhido, com homologação e produção separadas.

## 1. Decisões antes de começar

- [x] **Domínio**: `recantoferrari.com.br`, já registrado pela Paula (01/11/2026).
- [x] **Endereços**: produção em `portal.recantoferrari.com.br` e homologação em `testes.recantoferrari.com.br`, cada um com a API no mesmo endereço, em `/api` (sem um subdomínio só para a API e sem CORS). No DNS, os dois apontam para o IP da VPS.
- [x] `recantoferrari.com.br` e `www.recantoferrari.com.br` levando ao portal (pedido da Paula, 06/12/2026; no ar no mesmo dia, com HTTPS próprio e redirecionamento 302): registros A no Registro.br para o IP da VPS e os dois em `DOMINIOS_REDIRECIONAR` no `proxy.env` (ver `deploy/README.md` do backend).
- [x] **Hospedagem** (decisão da Paula, 01/11/2026): **VPS da Hostinger, plano KVM 2** (2 vCPU, 8 GB de RAM, 100 GB NVMe), **servidor no Brasil**, **Ubuntu sem painel**. Na mesma VPS ficam a API, o site, o PostgreSQL e os arquivos, com **dois ambientes separados** (homologação e produção), cada um com o seu banco e a sua pasta de arquivos.
  - Comparadas em 01/11/2026: Render (gerenciada, em dólar, cerca de 2 a 4 vezes mais cara com os dois ambientes), Square Cloud (gerenciada e brasileira, mas nova e focada em bots; os arquivos exigiriam mudar o código), Magalu Cloud (mais trabalhosa de montar) e Locaweb (sem vantagem sobre a Hostinger). A Hostinger compartilhada não roda Python: tem que ser VPS.
  - É autogerenciada: atualizações do sistema, segurança, HTTPS e backups ficam com o responsável técnico. A instalação fica automatizada (Docker, HTTPS automático, backup diário fora da VPS, roteiro de atualização).
  - VPS contratada em 02/11/2026 (acesso só por chave SSH; a senha root e a chave ficam no cofre de senhas da Paula). Roteiro de instalação, atualização, backup e migração: `deploy/README.md` no repositório do backend.
  - **Dá para migrar depois** para uma hospedagem gerenciada sem perder nada: o banco é PostgreSQL padrão (cópia com `pg_dump`), os arquivos ficam numa pasta, as configurações só no `.env`, e o domínio é apontado para o novo endereço. Por isso tudo roda em contêineres desde o começo. Roteiro de migração a escrever junto com a instalação.
- [x] **Banco de dados PostgreSQL**: na própria VPS, um banco por ambiente, com backup diário guardado fora da VPS.
- [x] **Onde ficam os arquivos** (fotos dos pets e do hidrômetro, anexos da ouvidoria, PDFs): na pasta de arquivos de cada ambiente, no disco da VPS (persistente), com backup diário junto do banco.
- [x] **Serviço de e-mail transacional** (decisão da Paula, 04/12/2026): **Brevo, plano grátis** (até 300 e-mails por dia, bem acima do que o portal envia), com o remetente `portal@recantoferrari.com.br`. Comparados: o Gmail (remetente @gmail.com, preso a uma conta pessoal), o e-mail pago da Hostinger (bom para caixas que recebem, fraco para envio automático) e o Resend (grátis só até 100 por dia). A Brevo só envia: as respostas vão para o `EMAIL_RESPONDER_PARA`. Trocar de serviço depois é só mudar o `.env` (o portal usa SMTP comum). Detalhes na seção 4.
- [x] **Responsável técnico** pela hospedagem, pelas senhas e pelos backups: **a Paula** (01/11/2026). Guardar os acessos num cofre de senhas, não em planilha.

## 2. Banco de dados

- [x] Criar o banco PostgreSQL e anotar a conexão (`postgresql://usuario:senha@host:5432/banco`). (produção no ar para testes em 06/12/2026, pelo `portal atualizar producao`): contêiner `rf-producao` (db), senha sorteada pelo `portal configurar producao`.
- [x] Na API, configurar `DATABASE_URL` com essa conexão (no `producao.env`).
- [x] Rodar as migrações: `python -m alembic upgrade head`. Elas já foram testadas em PostgreSQL 16. Na produção, rodam ao subir (06/12/2026: `a7c9e1f3b5d7`).
- [x] Criar o primeiro síndico: `python criar_primeiro_sindico.py` (`portal primeiro-sindico producao`). **Em 06/12/2026, a Paula, só para os testes**: antes dos dados reais, limpar o banco da produção e criar o síndico de verdade.
- [x] Backup diário com cópia fora da VPS (05/12/2026): todo dia às 3h, banco e arquivos de cada ambiente, guardados 14 dias na VPS e copiados para o Google Drive (acesso do rclone só à própria pasta). Até 06/12/2026, no Drive pessoal da Paula, só com os dados fictícios da homologação. Como configurar: `deploy/README.md` do backend.
- [x] Cópia no Drive do condomínio e criptografada (06/12/2026): destino `backup-cripto:` (rclone `crypt`, conteúdo e nomes criptografados) por cima do Google Drive do condomínio, porque os backups da produção terão dados reais dos moradores. As duas senhas da criptografia ficam no cofre de senhas da Paula: sem elas, ninguém abre os backups. Restauração testada na homologação.
- [x] Testar uma restauração pelo menos uma vez (na homologação, com um backup trazido do Drive). Feito em 06/12/2026, 19h38 (`portal restaurar`, que pede para digitar RESTAURAR): 77 usuários e 410 arquivos iguais aos de antes, login funcionando.
- [x] Conferir o cron das tarefas diárias (lembrete da véspera das reservas do salão, `portal tarefas`, às 8h; ver `deploy/README.md` no backend). Conferido em 06/12/2026: `portal backup todos` às 3h e `portal tarefas todos` às 8h, os dois com a produção. Backup da produção com cópia em `backup-cripto:producao`.
- [x] Não levar o `condominio.db` de desenvolvimento: ele só tem dados de teste. (A produção nasceu com banco PostgreSQL novo em 06/12/2026.)
- [x] Lixeira do OneDrive esvaziada (arquivo das senhas), em 12/12/2026.
- [ ] Drive pessoal da Paula: apagar a pasta `recantoferrari-backups` e, opcional, tirar o acesso do rclone na conta pessoal do Google. A Paula decidiu deixar para mais tarde (12/12/2026).
- [ ] **Nunca rodar `dados_ficticios.py` no banco de produção**: ele cria o condomínio de exemplo e, com `--apagar`, apaga tudo. O script recusa bancos que não sejam SQLite, a menos que se passe `--permitir-outro-banco`.

## 3. Variáveis do `.env` da API (produção)

Nunca subir o `.env` para o Git. No PaaS, as variáveis são preenchidas no painel do serviço.

| Variável | Em produção |
|---|---|
| `DATABASE_URL` | Conexão do PostgreSQL |
| `SECRET_KEY` | Chave nova e aleatória, diferente da de desenvolvimento: `python -c "import secrets; print(secrets.token_urlsafe(48))"`. Trocar essa chave desconecta todo mundo. |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | 480 (8 horas), ou o que a gestão decidir |
| `CORS_ORIGINS` | Endereço público do site, ex.: `https://portal.recantoferrari.com.br` |
| `SITE_URL` | Mesmo endereço do site. É usado nos links dos e-mails (convite, criar acesso). |
| `EMAIL_MODO` | `smtp` |
| `SMTP_HOST`, `SMTP_PORTA`, `SMTP_SEGURANCA`, `SMTP_USUARIO`, `SMTP_SENHA` | Brevo: `smtp-relay.brevo.com`, `587`, `starttls`, o login SMTP da conta (`…@smtp-brevo.com`) e uma **chave SMTP só da produção** (ver a seção 4) |
| `EMAIL_REMETENTE` | `portal@recantoferrari.com.br` (remetente verificado na Brevo) |
| `EMAIL_REMETENTE_NOME` | Condomínio Recanto Ferrari |
| `EMAIL_RESPONDER_PARA` | `condominiorecantoferrari@gmail.com`, o Gmail do condomínio (decisão da Paula, 06/12/2026; a mesma conta do Drive e do Google Cloud, que não depende de quem é síndico). A Brevo não recebe e-mails: sem isto, as respostas dos moradores se perdem |
| `GOOGLE_CLIENT_ID` | O mesmo ID do cliente já criado (ver item 5) |
| `PASTA_ARQUIVOS` | Caminho do disco persistente (ou trocar pelo bucket) |
| `AMBIENTE` | `producao` na produção e `homologacao` na homologação (faixa "Ambiente de testes" em todas as telas, com o texto de `ambiente.faixa_texto`) |
| `EMAIL_CAIXA_TESTES` | Só na homologação: a caixa que recebe todos os e-mails (hoje, o Gmail da Paula). Sem ela, os e-mails da homologação não saem. |
| `CONFIAR_NO_PROXY` | `true` quando a API estiver atrás de proxy (o normal em PaaS), para o registro de atividades gravar o IP real de quem acessou |

## 4. E-mail

Serviço: **Brevo, plano grátis** (decisão da Paula, 04/12/2026). A conta é da Paula. Como configurar o servidor: `deploy/README.md` do backend, seção "E-mail".

**Feito em 04/12/2026 (homologação):**
- [x] Conta na Brevo e domínio `recantoferrari.com.br` **autenticado** (sem o "subdomínio de marca", que é opcional e só muda o endereço dos links).
- [x] Registros no DNS do Registro.br (modo avançado), com os valores que a Brevo mostra em **Remetentes, domínios e IPs → Domínios**:

  | Tipo | Nome | Valor |
  |---|---|---|
  | TXT | (em branco, a raiz) | `brevo-code:…` |
  | CNAME | `brevo1._domainkey` | `b1.recantoferrari-com-br.dkim.brevo.com` |
  | CNAME | `brevo2._domainkey` | `b2.recantoferrari-com-br.dkim.brevo.com` |
  | TXT | `_dmarc` | `v=DMARC1; p=none; rua=mailto:rua@dmarc.brevo.com` |

  Os registros A de `portal` e `testes` (IP da VPS) continuam iguais. O SPF não é preciso: a Brevo só o pede com IP dedicado. O `p=none` do DMARC só monitora; pode endurecer (`quarantine`) depois de algumas semanas sem problemas. O domínio só pode ter **um** `_dmarc`.
- [x] Remetente **Condomínio Recanto Ferrari `<portal@recantoferrari.com.br>`**, verificado. O endereço não precisa existir como caixa. A Brevo cria também um remetente com o e-mail da conta (@gmail.com), que não deve ser usado.
- [x] Chave SMTP "Portal homologação" no `.env` da homologação. O login SMTP fica em **Configurações → SMTP e API → SMTP**.
- [x] **Só a VPS envia**: em **Segurança → IPs autorizados**, os dois endereços da VPS (`187.41.112.45` e `2a02:4780:6e:1233::1`), e o bloqueio de IPs não autorizados ligado para as chaves SMTP e de API. Se a VPS mudar de IP, o e-mail para até o IP novo ser autorizado.
- [x] Testes: `portal testar-email` e um "Esqueci minha senha" chegaram na caixa de entrada do Gmail, com **SPF, DKIM (recantoferrari.com.br) e DMARC aprovados** ("Mostrar original" no Gmail).

**Para a produção:**
- [x] Gerar outra chave SMTP, **"Portal produção"** (cada ambiente com a sua; dá para trocar uma sem mexer na outra). A Brevo mostra a chave uma vez só. **Feito em 06/12/2026**: variante Standard, sem expiração por data (termina em `…MghQeL`). A Brevo desativa a chave depois de **90 dias seguidos sem uso**: se a produção demorar mais que isso para abrir, gerar outra.
- [x] Preencher no `producao.env` as variáveis da seção 3, com o `EMAIL_RESPONDER_PARA` da administração. **Em 06/12/2026** o `producao.env` foi criado (`portal configurar producao`, permissão 600) com `EMAIL_MODO=smtp`, os `SMTP_*` (chave levada por `scp` e apagada dos dois lados, sem aparecer na tela), `EMAIL_REMETENTE` e `EMAIL_REMETENTE_NOME`. `EMAIL_RESPONDER_PARA` = `condominiorecantoferrari@gmail.com` (06/12/2026).
- [x] Testar: `portal testar-email producao seu@email.com`. Feito em 06/12/2026, 19h40, sem erro.
- [ ] Mandar um convite de verdade e conferir se o link abre o site público (não `localhost`).
- [ ] Apagar a senha de app do Gmail usada nos testes (myaccount.google.com/apppasswords), quando não for mais usada no computador.

**"Cancelar inscrição" no Gmail:** a Brevo põe em todos os e-mails, também nos do sistema, o cabeçalho que faz o Gmail mostrar "Cancelar inscrição" ao lado do remetente. No plano grátis não dá para tirar (só no Enterprise). Se o morador clicar, a Brevo **para de entregar** os e-mails do portal para ele (senha, convites, ouvidoria), e o portal não fica sabendo. Quando alguém disser que não recebe mais: Brevo → **Transacional → Contatos bloqueados** → desbloquear o e-mail. Vale dizer no comunicado aos moradores para não cancelar a inscrição dos e-mails do portal.

## 5. Login com Google

Desde 06/12/2026, o login com Google usa o projeto **"Portal Recanto Ferrari"** (ID `portal-recanto-ferrari`) no Google Cloud da **conta do condomínio**. O projeto antigo, de 19/10/2026, ficou na conta pessoal da Paula e só serviu para os testes. Quem já tinha ligado a conta Google continua entrando: o portal guarda o identificador da conta Google, que é o mesmo em qualquer projeto.

- [x] Projeto criado na conta do condomínio; **Branding** sem logo (com logo, o Google exige verificação), com a página inicial `https://portal.recantoferrari.com.br`, a política `.../documentos/politica`, os termos `.../documentos/termos` e o domínio autorizado `recantoferrari.com.br`.
- [x] **Público**: Externo, **Em produção** (o portal só pede nome e e-mail: sem verificação nem limite de usuários).
- [x] **Cliente** "Portal Recanto Ferrari" (Aplicativo da Web), ID `887228746137-ak5eflmb774fj5i0lc9c3jdv4tldlppt.apps.googleusercontent.com`, com as origens `https://portal.recantoferrari.com.br`, `https://testes.recantoferrari.com.br`, `http://localhost:5173` e `http://localhost`. Sem URI de redirecionamento; a chave secreta não é usada.
- [x] Homologação e `.env` do computador com o ID novo (06/12/2026); botão testado na homologação.
- [x] Produção: o mesmo ID em `GOOGLE_CLIENT_ID` do `producao.env` (06/12/2026).
- [ ] Opcional: em **IAM**, pôr uma segunda pessoa como proprietária do projeto (o síndico ou a Paula), para o condomínio não depender de uma conta só.
- [ ] Depois que a produção estiver funcionando: apagar o projeto antigo na conta pessoal da Paula.

## 6. Site

- [x] Criar o `.env.production` a partir do `.env.example` e preencher `VITE_API_URL` com o endereço público da API. (Site e API no mesmo endereço, em `/api`; o `portal atualizar` cuida disso.)
- [x] Gerar a versão: `npm run build`. O resultado fica em `dist/`. (Feito pelo `portal atualizar`.)
- [x] Publicar a pasta `dist/` e configurar a hospedagem para devolver `index.html` em qualquer caminho. (No ar em 06/12/2026.)
- [x] Conferir o HTTPS no site e na API (06/12/2026: Let's Encrypt, renovação automática; o site é gerado e publicado pelo `portal atualizar`).

## 7. Conteúdo, regras e LGPD

- [ ] **Termo de confidencialidade**: revisar o texto com o jurídico e salvar nas configurações (`termo_confidencialidade.texto`). Mudar o texto depois pede nova assinatura de todos.
- [ ] **Política de privacidade** e termos de uso: texto final revisado, publicado e com link no portal e no Google.
- [ ] **Contrato com a Auxiliadora Predial**: cláusula de proteção de dados, com ela como operadora.
- [ ] Revisar os textos padrão dos e-mails e os prazos nas configurações (validade do convite, prazo da leitura do hidrômetro, forma de cálculo da água, prazo para aderir aos serviços, texto da autorização de cobrança, prazo de guarda do registro de atividades).
- [ ] Confirmar com a gestão as decisões que ainda estão em aberto: [decisoes-gestao.md](decisoes-gestao.md).

## 8. Primeiros passos no ar

- [ ] Entrar como síndico, assinar o que for preciso e conferir as configurações.
- [ ] Cadastrar as unidades (ou importar a lista) e enviar os convites em pequenos grupos, para acompanhar se os e-mails chegam.
- [ ] O síndico entra com o e-mail oficial, `condominiorecantoferrari@gmail.com` (`cadastro.email_sindico`; decisão da Paula, 06/12/2026): criar o síndico real com ele (`portal primeiro-sindico producao --email condominiorecantoferrari@gmail.com`), depois de limpar o banco dos testes.
- [ ] Atribuir os cargos da gestão e o papel de administrador do site.
- **Troca de síndico (sempre que mudar a gestão)**: 1) o síndico que sai troca o e-mail dele para um pessoal (Minha conta → Trocar o e-mail) e confirma pelo link; 2) o novo síndico troca o dele para `condominiorecantoferrari@gmail.com` (ou o síndico que sai pede pelo ícone de e-mail em Pessoas) e confirma na própria conta do condomínio; 3) em Pessoas, passa o cargo de síndico. 4) Passar a senha da conta Google do condomínio. O portal lembra dos passos (aviso em Pessoas e no Início do síndico), mas não impede.
- [ ] Combinar com a gestão um canal para dúvidas dos moradores nas primeiras semanas.

## 9. Depois de publicado

- [ ] Acompanhar os e-mails com falha (tabela `emails_enviados`) e, na Brevo, os **logs** (Transacional → Logs: entregue, devolvido, bloqueado) e os **contatos bloqueados** (ver a seção 4).
- [ ] Conferir o backup do banco e das fotos uma vez por mês: se as cópias do dia aparecem no Drive (`rclone lsl backup-cripto:` na VPS; na tela do Drive os nomes estão embaralhados) e se o log (`/var/log/recantoferrari-backup.log`) não avisa "sem cópia fora da VPS". Apagar as cópias muito antigas pelo rclone (`rclone delete backup-cripto: --min-age 90d`; lá nada é apagado sozinho).
- [ ] A cada nova versão: `git pull` no servidor (ou deploy automático), `python -m pip install -r requirements.txt`, `python -m alembic upgrade head` e um novo `npm run build` do site.
