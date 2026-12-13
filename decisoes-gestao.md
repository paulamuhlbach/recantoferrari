# Decisões para a reunião com o síndico e o Conselho

Lista dos pontos que ainda precisam de uma decisão da gestão do condomínio. Para cada um, está como o portal funciona **hoje**, a **proposta** e um espaço para anotar a decisão.

Atualizada em 09/11/2026.

**Como usar**
- Marque o item com `[x]` quando ele for decidido e anote a decisão e a data na linha "Decisão".
- Muitas regras já são **configuráveis** no portal (marcadas com ⚙️). Nesses casos, decidir é só escolher o valor, sem mexer no código.
- Itens com 🔧 precisam de uma mudança no código se a decisão for diferente da proposta.
- Depois da reunião, as decisões entram na documentação (`arquitetura-mvp.md`) e saem desta lista.

---

## 1. Privacidade: quem vê o quê

- [ ] **O Conselho vê os dados pessoais em Unidades e em Pessoas?** 🔧
  - Hoje: os membros do conselho fazem parte da gestão e veem as casas e os moradores. No registro de atividades, eles já veem sem identificar as pessoas.
  - Proposta: decidir se o Conselho vê nomes, contatos e moradores das casas, ou só números e situações, como no registro.
  - Decisão:

- [ ] **Denúncias para o Conselho: só números, ou o texto sem identificar quem fez?** ⚙️🔧
  - Hoje: os membros do conselho veem só estatísticas, por categoria e andamento, sem texto, anexos, casa ou nome. Leem e respondem as denúncias o síndico, o subsíndico, o presidente do conselho e a administradora (o presidente sem precisar do termo, decisão de 28/10/2026).
  - Proposta: manter só as estatísticas. Mostrar o texto "anonimizado" é arriscado, porque o próprio texto costuma identificar a casa.
  - Decisão:

- [ ] **O perfil principal da casa vê os ex-moradores da casa?** 🔧
  - Hoje: só a gestão vê os ex-moradores.
  - Proposta: o principal vê nome e período de quem já morou na casa, sem contatos.
  - Decisão:

- [ ] **Texto do termo de confidencialidade** ⚙️
  - Hoje: texto provisório. Assinam o termo o administrador do site e a administradora do condomínio. O síndico e o presidente do conselho não assinam.
  - Proposta: revisar com o jurídico antes de publicar o portal. Mudar o texto depois pede nova assinatura de todos.
  - Decisão:

- [ ] **Política de privacidade e termos de uso**
  - Hoje: ainda não há texto final.
  - Proposta: texto revisado pelo jurídico, publicado no portal e com link no login do Google.
  - Decisão:

- [ ] **Prazo de guarda do registro de atividades** ⚙️
  - Hoje: 5 anos (pode ser de 1 a 20).
  - Decisão:

## 2. Cadastro dos moradores

- [ ] **Quem aprova os moradores indicados quando o síndico não está?** ⚙️
  - Hoje: só o síndico. Há uma opção para a administradora aprovar também.
  - Proposta: manter só o síndico como padrão, com a opção de incluir o subsíndico e a administradora.
  - Decisão:

- [ ] **O perfil principal saiu da casa sem passar a função para outro morador** 🔧
  - Hoje: a gestão troca o principal pela tela da casa.
  - Proposta: o síndico define o novo principal.
  - Decisão:

- [ ] **Quem recebe os avisos de troca do principal e de saída de morador?** 🔧
  - Hoje: só o síndico.
  - Proposta: manter só o síndico, ou incluir o subsíndico e a administradora.
  - Decisão:

- [ ] **Parentesco quando o principal muda** 🔧
  - Hoje: o parentesco de cada morador é apagado, para o novo principal informar o parentesco em relação a ele.
  - Decisão:

## 3. Parte financeira de cada casa

- [ ] **Quem é indicado começa vendo a parte financeira?** ⚙️
  - Hoje: não. O morador indicado começa com "Só os serviços", sem valores e cobranças. O principal muda para cada pessoa.
  - Decisão:

- [ ] **Quem passa a função de principal continua vendo a parte financeira?** 🔧
  - Hoje: sim. O novo principal pode tirar esse acesso depois.
  - Decisão:

## 4. Administradora do condomínio (Auxiliadora Predial)

- [ ] **Cláusula de proteção de dados no contrato com a Auxiliadora**
  - Proposta: incluir no contrato uma cláusula da LGPD, com a Auxiliadora como operadora dos dados dos moradores.
  - Decisão:

- [ ] **A administradora pode trocar o perfil principal de uma casa?** ⚙️
  - Hoje: não, só o síndico.
  - Decisão:

- [ ] **Com quantos dias de antecedência o síndico é avisado do fim do contrato?** ⚙️
  - Hoje: 30 dias.
  - Decisão:

## 5. Senha e entrada no portal

- [ ] **Por quanto tempo vale o link de "Esqueci a senha"?** ⚙️
  - Hoje: 60 minutos (pode ser de 15 minutos a 24 horas).
  - Decisão:

- [ ] **Trocar a senha desconecta o portal nos outros aparelhos?** ⚙️
  - Hoje: sim. Assim, se alguém descobriu a senha, perde o acesso quando a pessoa cria uma senha nova.
  - Decisão:

- [ ] **Quem ainda não criou o acesso e usa "Esqueci a senha"** 🔧
  - Hoje: recebe um link novo para criar o acesso, sem precisar pedir ao síndico. Isso vale só para quem já foi aprovado.
  - Decisão:

- [x] **Com qual e-mail o síndico entra?** ⚙️
  - Decisão da Paula (06/12/2026): **sempre o `condominiorecantoferrari@gmail.com`**, a conta Google oficial do condomínio, que passa de um síndico para o outro. Assim os avisos e o histórico não mudam a cada gestão. Fica na configuração `cadastro.email_sindico`, que o síndico pode mudar. O portal só avisa quando o síndico usa outro e-mail; não impede.
  - Na troca de síndico: o síndico que sai troca o e-mail para um pessoal; depois o novo síndico troca o dele para o do condomínio (a confirmação chega na própria conta do condomínio); por fim, o cargo passa em Pessoas. A senha da conta Google também passa para o novo síndico (ela dá acesso ao Drive dos backups e ao Google Cloud do login).

- [ ] **Por quanto tempo a pessoa fica conectada sem precisar entrar de novo?**
  - Hoje: 8 horas.
  - Decisão:

## 6. Leitura do hidrômetro e cálculo da água

O envio, a conferência e o cálculo já funcionam (31/10/2026). Falta a gestão confirmar os valores.

- [ ] **Prazo de envio da leitura** ⚙️
  - Hoje: até o dia 10 de cada mês. Depois do prazo, o portal aceita a leitura marcada como "enviada com atraso", e quem calcula decide se ela entra no boleto.
  - Proposta: manter.
  - Decisão:

- [ ] **Onde fica a leitura do hidrômetro no portal**
  - Hoje: no menu da conta ("Leitura do hidrômetro") e num cartão em "Precisa da sua resposta", no Início, enquanto a casa não envia. Não está na navegação principal.
  - Proposta: manter.
  - Decisão:

- [ ] **Quando o consumo é "fora do padrão"** ⚙️
  - Hoje: quando passa de 3 vezes a média da casa nos últimos 6 meses.
  - Proposta: manter.
  - Decisão:

- [ ] **Quem recebe o e-mail de cada leitura, quem confere e quem calcula a água** ⚙️
  - Hoje: o e-mail vai para o síndico. Conferem as leituras e calculam a água o síndico e a administradora do condomínio. O conselho vê o painel, sem conferir.
  - Proposta: manter. Se o subsíndico for ajudar, basta incluí-lo nas configurações.
  - Decisão:

- [ ] **Forma de cálculo da água** ⚙️
  - Hoje: a sugestão é o valor do m³ vezes o consumo de cada casa. A outra forma é o rateio da conta da concessionária pelo consumo de cada casa. Quem calcula escolhe a cada mês.
  - Proposta: definir com a administradora qual forma o condomínio usa hoje no boleto.
  - Decisão:

- [ ] **Casas que não enviaram a leitura** ⚙️
  - Hoje: cobradas pela média dos últimos 3 meses da casa; sem histórico, pela média do condomínio no mês. A outra opção é não cobrar no mês. A primeira leitura de uma casa é cobrada pela média do condomínio (decisão da Paula, 31/10/2026).
  - Proposta: manter a média.
  - Decisão:

## 7. Serviços com adesão

- [ ] **Quem abre e gerencia as ofertas de serviço** ⚙️
  - Hoje: só o síndico.
  - Proposta: manter. Outros cargos (ex.: subsíndico) podem entrar nas configurações.
  - Decisão:

- [ ] **Prazo para aderir** ⚙️
  - Hoje: o portal sugere 2 dias antes da data do serviço, e o síndico muda a cada oferta.
  - Proposta: manter.
  - Decisão:

- [ ] **Quem da casa pode aderir** 🔧
  - Hoje: o perfil principal e quem ele liberou com acesso financeiro, porque a adesão gera cobrança no boleto. Os demais moradores veem a oferta e quem aderiu.
  - Proposta: manter.
  - Decisão:

- [ ] **Texto da autorização de cobrança** ⚙️
  - Hoje: "Autorizo a cobrança de {valor} no boleto do condomínio de {mes} da Casa {casa}.", que a pessoa marca antes de aderir.
  - Proposta: revisar com a administradora.
  - Decisão:

## 8. Página inicial e coleta de lixo

- [ ] **O que cada perfil vê primeiro no Início** ⚙️
  - Hoje (desde 01/11/2026, pedido da Paula): quem tem cargo na gestão (e a administradora) vê duas abas, **"Para você"** e **"Para gestão"**, e entra em "Para você". Em "Para você": o aviso de respostas da Ouvidoria, os avisos, "Precisa da sua resposta" (ofertas de serviço não respondidas e a leitura do hidrômetro), os atalhos (enviar demanda, minhas demandas, regras) e a coleta de lixo. Em "Para gestão": Ouvidoria (com o número do que chegou de novo), publicar aviso, leituras e serviços. Quem é só morador não tem abas.
  - Proposta: manter. A aba que abre primeiro e a ordem dos blocos se mudam nas configurações, sem mexer no código.
  - Decisão:

- [ ] **Ecoponto indicado aos moradores** ⚙️
  - Hoje: Ecoponto Niterói (Rua Paulo Fonteles, 1560), com o mapa no Início. Ele não recebe pilhas, baterias e lâmpadas; o texto orienta a levar esses itens aos pontos de coleta de lojas e supermercados.
  - Proposta: manter e conferir os dias da coleta de lixo do condomínio (ainda não informados no portal).
  - Decisão:

## 9. Para publicar o portal

Detalhes no [para-publicar.md](para-publicar.md).

- [ ] **Domínio** (ex.: `portal.recantoferrari.com.br`): quem registra e paga.
- [ ] **Hospedagem e e-mail do condomínio**: provedor e custo mensal.
  - Hoje (decisões da Paula): VPS da Hostinger (01/11/2026) e e-mail pela Brevo, plano grátis, com o remetente `portal@recantoferrari.com.br` (04/12/2026). O custo mensal é só o da VPS. As respostas dos moradores aos e-mails do portal vão para o Gmail do condomínio, `condominiorecantoferrari@gmail.com` (decisão da Paula, 06/12/2026).
- [ ] **Responsável técnico** pelas senhas, pela hospedagem e pelos backups.
- [ ] **Canal para dúvidas dos moradores** nas primeiras semanas.

## 10. Apps externos, pagamento e portaria (Fases 4 e 5)

Detalhes no `arquitetura-mvp.md` (módulo 6 e seção 7.1).

- [ ] **Quem vê o botão "Pagar o condomínio"** (Fase 4) ⚙️
  - Proposta: o perfil principal da casa e quem tem acesso financeiro. O botão abre o portal da administradora contratada (hoje, Auxiliadora Predial); boletos não ficam no portal.
  - Decisão:

- [ ] **Prestação de contas no portal**
  - Proposta: a administradora (ou o síndico) publica o balancete do mês em Documentos, com aviso no mural.
  - Decisão:

- [ ] **Perguntas à Rosser sobre o Condfy** (quem envia: síndico ou Paula, com o síndico em cópia)
  - Integração ou exportação do cadastro de moradores, para o morador não se cadastrar duas vezes; se a foto do rosto pode ser enviada; link direto para as câmeras; custo.
  - Decisão:

- [ ] **Contrato com a Rosser**
  - Conferir quem paga o Condfy, o que acontece com os cadastros e as fotos se o condomínio trocar de empresa, e se o condomínio tem usuário e senha de administrador do gravador das câmeras (os equipamentos são do condomínio).
  - Decisão:

## 11. Reservas do salão de festas (09/11/2026)

Detalhes no `arquitetura-mvp.md` (módulo 8). Decidido pela Paula: reserva por dia, limpeza por conta de quem usa, aprovação pelo síndico, subsíndico e presidente do conselho, fila pela ordem de chegada (com o histórico da casa para avaliar), taxa no boleto e suspensão de casas.

- [ ] **Valor da taxa de uso do salão** ⚙️
  - Hoje: em branco (sem taxa) até a gestão preencher em Reservas → Espaços.
  - Proposta: informar o valor atual cobrado pela administradora.
  - Decisão:

- [ ] **Regras do salão (Anexo I do Regimento Interno)** ⚙️
  - Hoje: um texto inicial tirado do Regimento Interno e do Regulamento Interno (uso só por moradores, silêncio das 22h às 8h, limpeza e danos, responsabilidade pelos convidados, suspensão de 3 a 12 meses). O Anexo I, que traz as regras do salão, não foi encontrado.
  - Proposta: localizar o Anexo I e colar o texto em Reservas → Espaços.
  - Decisão:

- [x] **Horário de silêncio que vale**
  - O Regimento Interno diz 22h às 8h; o Regulamento Interno de 2008 dizia 22h às 8h e 12h às 14h nos dias úteis, e 22h às 10h e 12h às 13h nos fins de semana e feriados.
  - Decisão (Paula, 09/11/2026): vale o **Regimento Interno: silêncio das 22h às 8h**. Está nas regras do salão e nos e-mails de confirmação e de lembrete.

- [ ] **Antecedência e cancelamento** ⚙️
  - Hoje: pedir de 2 a 90 dias antes; a casa cancela uma reserva confirmada pelo portal até 7 dias antes (depois, só a gestão).
  - Proposta: manter.
  - Decisão:

- [ ] **Quem pede a reserva** ⚙️
  - Hoje: o perfil principal da casa e quem tem acesso financeiro, porque há taxa.
  - Proposta: manter (a outra opção é qualquer morador).
  - Decisão:

- [ ] **Caução**
  - Hoje: não há caução no portal.
  - Proposta: manter sem caução; danos seguem o Regulamento Interno (Art. 14).
  - Decisão:

- [ ] **Pedidos que chegam por WhatsApp, Condfy ou pessoalmente**
  - Hoje: a gestão registra no portal (já confirmada, sem os limites de antecedência), para o calendário ser o registro único.
  - Proposta: avisar os moradores de que, a partir da abertura, o pedido é pelo portal; a gestão continua registrando os que chegarem por outros meios.
  - Decisão:

## 12. Ocorrências: notificações e multas (05/12/2026)

Detalhes no `arquitetura-mvp.md` (módulo 9). Decidido pela Paula: registram o síndico, o subsíndico, o presidente do conselho e a administradora; só o síndico multa; todo o conselho vê; reincidência é o mesmo tipo nos últimos 12 meses; da casa, só o responsável vê e recorre; o recurso é decidido pelo síndico e pelo conselho; abrir a notificação no portal é a ciência da casa; sem leitura, carta impressa (com duas testemunhas se recusar).

- [ ] **Salário mínimo de referência da multa** ⚙️
  - Hoje: R$ 1.884,75 (piso regional do RS, faixa 1, desde maio de 2026). A primeira multa é a metade (R$ 942,38) e dobra a cada reincidência do mesmo tipo, até 10 salários.
  - Onde muda (06/12/2026): Ocorrências → aba Tipos → "Regras das multas" (síndico ou administrador do site), com o salário, o % da 1ª multa e o teto. O síndico ainda decide o valor de cada multa ao aplicar.
  - Proposta: confirmar se o Regimento fala do mínimo nacional ou do regional, e qual faixa.
  - Decisão:

- [ ] **Prazo para recorrer** ⚙️
  - Hoje: 15 dias da ciência (leitura no portal ou entrega da carta). O recurso não suspende a cobrança.
  - Proposta: manter; o Regimento não fixa prazo.
  - Decisão:

- [ ] **Dias sem leitura até a carta impressa** ⚙️
  - Hoje: 5 dias. Depois disso, a gestão vê o alerta, imprime a carta e registra a entrega.
  - Decisão:

- [ ] **Tipos de infração** ⚙️
  - Hoje: 14 tipos sugeridos a partir do Regimento Interno (2 ligados ao salão), editáveis em Ocorrências → Tipos.
  - Proposta: o conselho revisa os nomes e as regras, que vão no texto da notificação.
  - Decisão:

- [ ] **Textos oficiais da notificação e da multa** ⚙️
  - Hoje: um texto sugerido (configurações `ocorrencias.texto_notificacao` e `ocorrencias.texto_multa`), guardado em cada notificação no momento do envio.
  - Proposta: o síndico e a administradora revisam antes da abertura.
  - Decisão:

---

## 13. Avisos pelo WhatsApp (12/12/2026)

Detalhes no `arquitetura-mvp.md` (módulo 3). Decidido pela Paula: duas etapas. **Etapa 1 (pronta): envio manual**, sem custo, pelo WhatsApp Business do condomínio numa lista de transmissão; o aceite vale para todos com login; o convite aparece no Início dos moradores, com "Agora não"; o rodapé padrão é "Para falar com a gestão, use a Ouvidoria no portal."; o número do condomínio fica vazio por enquanto. **Etapa 2: API oficial da Meta**, com chip exclusivo e envio automático, depois da autorização do síndico.

- [ ] **Número e celular do condomínio**
  - Proposta: um celular do condomínio com o WhatsApp Business, guardado com o síndico; o número vai nas configurações (Lista do WhatsApp → Configurações). Sem o número, os moradores não conseguem salvar o contato, e a lista de transmissão só chega a quem salvou.
  - Decisão:

- [ ] **Quem envia os avisos**
  - Proposta: síndico, subsíndico e administrador do site (padrão de `whatsapp.cargos_envio`).
  - Decisão:

- [ ] **Texto do aceite, política de privacidade e termos de uso**
  - Proposta: revisão jurídica das cláusulas sugeridas em `whatsapp-politica-termos.md` antes de ligar o modo manual em produção.
  - Decisão:

- [ ] **Etapa 2: API oficial da Meta**
  - Proposta: avaliar quando a lista passar de 256 pessoas (limite da lista de transmissão) ou quando o envio manual pesar. Precisa de chip exclusivo, conta na Meta e modelo de mensagem aprovado; custo por conversa.
  - Decisão:

## Para a Paula decidir (não precisa da reunião)

- [ ] Ações das tabelas de Unidades e dos cartões de pets: trocar os botões de texto por ícones, como em Minha casa.
- [ ] Ícones próprios para "avaliação jurídica" (hoje `lock`; candidato `gavel`) e para o contrato (hoje `description`; candidato `badge`).
- [ ] Texto da faixa do Início da administradora (hoje é o mesmo dos moradores).
