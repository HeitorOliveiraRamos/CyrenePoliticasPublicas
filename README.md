# Política de Privacidade — CyreneBot

**Última atualização: 2 de janeiro de 2027.** *(English version below / versão em inglês no fim.)*

CyreneBot é um bot do Discord sobre o jogo Honkai: Star Rail. Esta página explica, sem rodeio, o
que ele guarda sobre você, por quanto tempo, com quem isso é compartilhado, como pedir a exclusão
e quais registros permanecem.

**Responsável pelos dados:** Heitor Oliveira Ramos — contato em [Contato](#contato).
As regras de uso do bot estão nos [Termos de Serviço](TERMOS.md).

---

## 1. O que eu guardo, e por quê

| O quê | Quando entra | Pra quê |
|---|---|---|
| Seu ID de usuário do Discord e seu nome de exibição atual | Na primeira vez que você fala comigo ou usa um comando | É o que liga uma coisa à outra: sua nota, sua memória, seu UID. O nome existe pra eu te chamar pelo nome |
| O texto que você escreve no `/memoria`, seu ID e o escopo de servidor ou DM | Só quando você abre o `/memoria` e escreve | Lembrar de você naquele escopo, sem levar a memória de outro servidor ou DM. É livre: você decide o que vai ali |
| Seu UID do jogo (`/uid`) | Só quando você roda o `/uid` | Buscar sua vitrine pública no jogo pros comandos `/build`, `/perfil` e `/rank`, e, se o seu histórico de batalha da HoYoLAB estiver público, seu endgame pro `/perfil` e pro `/endgame` e pras médias de quem usa a Cyrene (seção 4) |
| Sua preferência pessoal de idioma (`/preferencias`) | Só quando você escolhe um idioma no `/preferencias` | Responder no idioma escolhido nos comandos privados, formulários e DMs; apagada na hora pelo `/apagar-meus-dados` |
| Fim de jogo do seu UID lido da HoYoLAB: times, eidolons, ciclos ou pontos, estrelas, buff, e quando foi a última consulta | Quando seu `/perfil` ou `/endgame` é aberto e numa varredura automática de todo UID vinculado, sem você precisar fazer nada, se o histórico estiver público | O card do `/endgame` com os seus times, e as médias de ciclos e pontos e times usados, entre quem usa a Cyrene (seção 4) |
| Resumo e Universos do seu UID lidos da HoYoLAB: dias ativos, baús abertos, o brasão do rank da Arbitragem de Anomalias e o progresso nos modos do Universo (Divergente, Simulado, Desastre do Enxame, Ouro e Engrenagens e Domínio Incógnito), com a data da leitura | Quando seu `/perfil` é aberto (os Universos só quando alguém abre a página deles), se o histórico estiver público | Mostrar no card do `/perfil`. Só a última leitura de cada UID fica guardada, pro card continuar mostrando os números, com a data, quando a HoYoLAB não puder ser consultada (seção 4) |
| Conteúdo das mensagens que você endereça a mim | Menção ou resposta a uma mensagem minha | Entender a pergunta e responder |
| Evidências factuais e fontes sobre o jogo | Quando uma consulta elegível sobre HSR encontra informação reutilizável | Cache de evidências, sem compartilhar a resposta personalizada. Entradas antigas de respostas deixam de ser usadas e seguem a poda da seção 3 |
| Nota das suas builds, apelido no jogo, e a build de cada personagem da vitrine como estava quando foi vista: nível, eidolon, cone de luz, relíquias, atributos e a roupa que ela veste | Quando você, ou alguém apontando pra você, roda o `/build` ou o `/perfil`, e quando o dono do bot relê de uma vez as vitrines dos UIDs vinculados | Montar o card (com a arte da roupa vestida) e o ranking do `/rank`; recalcular sua nota quando os pesos da avaliação mudam; avaliar no `/build` uma personagem que já saiu da vitrine (a build salva continua visível pra quem rodar `/build` sobre você, com a data em que foi vista); e dizer à IA quais personagens a conta tem, com eidolon e cone, ao sugerir times |
| Guias (`/guia`) e tier lists (`/tierlist`) que você escreve, com as imagens que você mesma envia | Enquanto você usa esses comandos | São o conteúdo que você está criando; ficam ligados a você pra você poder editar e continuar de onde parou |
| Advertências de moderação (`/avisar`) | Quando um moderador do servidor te adverte | Histórico de moderação daquele servidor. Guarda também quem aplicou a advertência |
| Registros de moderação e ações da Cyrene (`registro_acao_servidor`) | Quando a Cyrene executa uma ação de moderação ou do servidor (comandos `/`, ações confirmadas no chat, ações feitas no painel, scripts automáticos ou rotinas do sistema) ou recebe eventos externos de moderação do Discord (timeout, remoção de timeout, ban, unban e expulsão) | Auditoria do servidor, consultas feitas via IA (filtradas pelas permissões do solicitante) e contagens por janela em scripts automáticos. Guarda IDs do servidor, alvo, moderador, canal e cargo, tipo, origem, duração, quantidade, motivo, resumo curto e data — nunca conteúdo bruto de mensagens do chat. Administradores do servidor consultam esses registros na tela Moderação do painel. Opcionalmente, ações executadas pela Cyrene também são enviadas aos canais de registro que o servidor escolher, que podem ser diferentes para punições, rotina, scripts e problemas |
| Restrições de acesso à IA (`/acesso-ia`) e alertas de convivência da Cyrene | Quando um administrador ou cargo autorizado pausa/bloqueia seu acesso à IA no servidor, ou quando a Cyrene registra um aviso/alerta no canal configurado do servidor (IDs do servidor/usuário/canal/mensagem, categoria e resumo curto) | Impedir o uso da IA no servidor enquanto a restrição estiver ativa e avisar a equipe em texto com o link da mensagem original. Alertas são podados em 30 dias, removidos por `/apagar-meus-dados` e ficam fora dos backups de rotina; restrições ativas seguem a mesma regra das advertências |
| Identidade Discord, servidores, permissões, sessão e tokens OAuth do dashboard | Quando você entra no painel com Discord | Confirmar quais servidores você pode administrar; tokens ficam somente na memória do backend |
| Preferências da Cyrene por servidor, poderes conversacionais e auditoria de alterações | Quando um administrador configura o bot pelo Discord ou painel, ou confirma uma ação da IA no servidor | Aplicar a configuração e registrar autor, servidor, ação, data e resultado, sem copiar regras, mensagens ou segredos para a auditoria |
| Índice opt-in de histórico do servidor (texto visível, anexos resumidos, autor, canal e data — janela móvel de 30 dias) | Somente quando um administrador ativa explicitamente "Busca indexada no histórico" no painel (`cyrene.expressopompom.com`) para canais autorizados | Permitir buscas de histórico por conversa respeitando permissões de leitura (`VIEW_CHANNEL` + `MESSAGE_HISTORY`). Sincronizado em edições/exclusões, podado em 30 dias, apagado na hora ao desligar/excluir canal, apagado por autor em `/apagar-meus-dados` e fora dos backups de rotina (veja a seção 6 sobre cópias integrais) |
| Ações pendentes de confirmação da IA (tipo, resumo, motivo, IDs do solicitante, servidor, canal e, quando disponível, mensagem. Os parâmetros podem incluir IDs de cargos e dos membros afetados) | Quando alguém autorizado solicita uma alteração ou ação de moderação por conversa | Mostrar a confirmação e revalidar as permissões. O prazo para confirmar é de 10 minutos. O registro entra na poda diária após 30 dias e fica fora dos backups de rotina (seção 6). `/apagar-meus-dados` remove os pedidos que você fez. Se outra pessoa pediu a ação, use [Contato](#contato) para solicitar revisão |
| Automações do servidor (avisos agendados/recorrentes, sorteios e participantes, painéis de cargos, inscrições de eventos e participantes, cargos temporários e ações temporárias `acao_temporaria` — incluindo consultas agendadas diferidas, como consultas pessoais em DM, e ações/reversões de permissão temporárias pré-confirmadas — IDs do servidor/canal/mensagem/usuário, conteúdo/embed, regras de cargo/permissão e prazos) | Somente quando um administrador ativa o poder correspondente no painel (`cyrene.expressopompom.com`) e um membro autorizado cria a automação ou um usuário clica para participar | Executar avisos programados, consultas e tarefas agendadas, gerenciar sorteios, inscrições, painéis de cargos e expirar/reverter cargos, permissões e ações temporárias. Registros encerrados/resolvidos (incluindo `acao_temporaria`) são podados após 30 dias da resolução (painéis de cargos ficam ativos até remoção); removidos ao retirar o bot do servidor, apagáveis por usuário em `/apagar-meus-dados`, e excluídos dos backups de rotina (painéis de cargos podem entrar nos backups). Veja as exclusões e as cópias integrais na seção 6 |
| Política de IA, consumo agregado e recibos técnicos de atendimento | Quando a IA é solicitada ou o operador altera a política | Aplicar franquias, evitar cobrança duplicada e reconciliar entregas, sem gravar conteúdo de conversa nesses registros |

O catálogo público do jogo (personagens, relíquias, banners, materiais) não é um perfil de usuário.
Estatísticas públicas de terceiros de LvlUrArti/MocData são guardadas de forma anônima: registros individuais e builds nas três fases mais recentes e agregados históricos, ligados apenas pelo contador anônimo da fonte, sem vínculo com contas do Discord ou UIDs do jogo.

### Leitura de contexto do Discord

O bot solicita acesso ao conteúdo de mensagens (`MESSAGE_CONTENT`) e a informações de membros
(`GUILD_MEMBERS`), mas não à presença (`GUILD_PRESENCES`). Ter acesso técnico não significa guardar
todo o histórico: há leituras pontuais de mensagens que não foram dirigidas ao bot.

O `/contexto-do-canal` consulta as últimas 50 mensagens por padrão (configurável entre 1 e 100).
O recorte enviado ao modelo configurado inclui nome e ID do autor, horário, link e texto visível,
com até 2.000 caracteres de texto por mensagem e orçamento de 20.000 caracteres para o recorte.
No servidor, quem pede precisa poder ver o canal e ler seu histórico. As regras de `/permissoes`
e de comandos por canal do painel também se aplicam; sem bloqueio configurado, permitem o uso. O resumo é efêmero, visível só a quem
pediu, e essa função não grava o histórico consultado no banco do bot.

Uma resposta pode também consultar até 10 mensagens recentes do canal para entender a conversa
ao redor, sob demanda e com verificação das permissões de leitura do solicitante. Esse contexto pode
conter falas de terceiros e ser enviado ao modelo. Informações de membros citados, como nome,
cargos, datas de entrada/criação e a memória manual de servidor (quando marcada como compartilhável
pelo próprio membro), bem como informações dos canais visíveis e do servidor também podem compor o
contexto. Para o `/rank` do servidor, o bot verifica se os jogadores estão no servidor
e consulta os apelidos dos
IDs que já têm notas de build. Esse fluxo não enumera todos os membros.

Para listar os membros de um cargo, comparar dois cargos ou contar quais estão em uso ou vazios,
a Cyrene pode pedir ao Discord a lista completa de membros do servidor, inclusive quem nunca falou
com ela. A triagem de entradas recentes também pode consultar essa lista quando a administração
habilita a função e quem pede tem permissão. A Cyrene cruza IDs, cargos e, na triagem, datas de
entrada e criação de conta. O resultado pode incluir nomes, IDs e contagens, ir para o modelo
configurado e aparecer na resposta no canal. A consulta não cria um cadastro permanente do
servidor. As respostas e os registros de teste têm regras próprias de retenção (seções 2 e 3).

Nos canais de anúncios configurados do Expresso Pom-Pom, a Cyrene usa publicações do jogo
para responder a perguntas sobre HSR. Guarda o texto e os campos de texto dos embeds, IDs de
canal, mensagem e referência, link, data, fonte e classificação. Não há campo de ID do autor
nessa base, mas o texto pode identificar pessoas.

Se um administrador habilitar explicitamente **Contexto recente de conversa do canal** no painel
(`cyrene.expressopompom.com`), o bot mantém **somente em memória RAM** (nunca gravado no banco de
dados nem em backups) um buffer efêmero das últimas 80 mensagens (TTL de 30 minutos) dos canais em
que responde e em que o contexto não foi desligado, nunca dos silenciados em `/permissoes`,
sincronizado em edições, exclusões e remoção de canal ou saída do servidor. Desligar o contexto ou
as respostas de um canal no painel apaga na hora o recorte dele. Esse recorte só entra no contexto quando o pedido referencia a conversa ao redor (perguntas
autossuficientes sobre HSR não recebem chat paralelo) e sempre confere `VIEW_CHANNEL` e
`MESSAGE_HISTORY`. Em cadeias longas de respostas, o bot pode compartilhar o resumo conversacional
do fio (em RAM, por até 2 horas, mantendo UIDs e memórias aprendidas estritamente privados por autor)
e compactar turnos antigos em segundo plano usando o modelo de compactação configurado.

Quando alguém pede por conversa uma ação, uma busca ou uma informação sobre um membro citado só pelo
nome (por exemplo, silenciar alguém, procurar as mensagens de um autor ou perguntar quem é), o bot
procura no Discord quem tem o nome começando assim e, para ver quem está na conversa, lê as últimas
100 mensagens do canal atual. Dessas mensagens usa só quem escreveu, quando e quem foi mencionado,
não o texto; essa leitura só acontece se quem pediu puder ler o histórico do canal. Se o nome não
bastar para saber quem é, vão para o modelo configurado o nome de exibição, o nome de usuário, o ID
e há quanto tempo falaram os candidatos (até 5) ou, sem nenhum, até 20 pessoas recentes do canal.
Essa consulta não grava nada no banco.

**A permissão de leitura de quem pede um resumo não é consentimento individual dos autores.**
Não mencionar o bot não impede essas leituras de contexto.

**Controle por canal.** No painel, a administração liga ou desliga cada ação separadamente em cada
canal: responder, participar, reagir, comandos, scripts do servidor, contexto recente e histórico.
Desligar só as respostas não impede a leitura feita pelas outras ações que continuarem ligadas ali.
Silenciar um canal em `/permissoes` ou no painel desliga todas de uma vez, menos os scripts do
servidor, que têm a própria chave por canal no painel.

**Participação espontânea por canal (opt-in no painel).** Se um administrador habilitar explicitamente **Participação espontânea** no painel (`cyrene.expressopompom.com` → **Recursos e poderes**) e escolher os canais permitidos — controle independente das reações automáticas e dos emotes nas respostas (`emotes_leitura`), e que sempre exclui canais silenciados em `/permissoes` — o bot mantém **somente em memória RAM** (nunca gravado no banco de dados nem em backups) um recorte efêmero das últimas 25 mensagens (TTL de 30 minutos) desses canais, sincronizado em tempo real em edições, exclusões, remoção do canal, saída do servidor ou alteração no painel. O administrador escolhe um perfil de frequência (`baixa`, `normal`, `alta` ou `personalizada` com ajuste fino de chance de avaliação, intervalo por canal e limite diário de respostas) e decide se chamados pelo nome `"Cyrene"` sem `@menção` devem ser atendidos, o que só vale nos canais em que ela responde. Quando a amostragem/frequência configurada dispara, o trecho recente em RAM é enviado ao modelo de decisão configurado (API Gemini Decisions do Google, seção 4) para avaliar se houve chamado à Cyrene sem `@menção` (quando habilitado) ou abertura leve para um comentário curto (vetando desabafos sérios, brigas, conversas privadas e moderação). No modo ativo (`live`), se a avaliação aprovar, esse recorte em RAM é enviado ao provedor de voz configurado para gerar uma resposta breve no canal, **sem** acionar aprendizado automático de memórias nem ferramentas de gestão/moderação do servidor. No modo sombra (`shadow`), o bot não publica no canal monitorado e pode enviar apenas o veredito de calibração (pontuações, prévia curta e link) ao canal de testes do operador. O recurso começa **desligado por padrão** em todos os servidores.

**Reações automáticas (opt-in por servidor no painel).** Controle independente de **Emotes e figurinhas nas respostas** (`emotes_leitura`) e da participação espontânea, sempre excluindo canais silenciados em `/permissoes`. Quando um administrador habilita **Reações automáticas** no painel (`cyrene.expressopompom.com` → **Recursos e poderes**), pode definir o modo de canais (todos exceto os marcados ou somente os canais marcados), a chance de avaliação (0% a 100%), cooldowns por canal e por pessoa e o limite diário por servidor (padrão 1.500/dia, de 0 a 5.000). Para decidir se reage com emoji ou emote do servidor, o bot mantém **somente em memória RAM** um recorte efêmero das últimas 12 mensagens (TTL de 20 minutos) de cada canal elegível — purgado imediatamente ao desligar o recurso, excluir/remover um canal, silenciá-lo ou retirar o bot do servidor — e pode enviar ao Gemini Decisions do Google o nome do canal, nomes de exibição e trechos recentes, inclusive de quem não mencionou o bot. Nos canais em que ela não responde, mensagens que a mencionam também podem ser avaliadas para reação. O bot pode registrar em log operacional o canal e o resultado da decisão. No modo sombra (`shadow`), em vez de reagir, pode enviar uma prévia, o nome do autor e o link da mensagem ao canal configurado para relatórios. O recurso começa **desligado por padrão** em novos servidores (servidores que já tinham `emotes_leitura` ativo antes da separação mantêm o comportamento anterior até o administrador ajustar no painel).

Se um administrador habilitar explicitamente **Busca indexada no histórico (30 dias)** no painel
(`cyrene.expressopompom.com`), o bot passa a manter um índice de texto das mensagens nos canais
escolhidos (sempre excluindo canais silenciados em `/permissoes`), incluindo um carregamento inicial
em segundo plano de até 1.000 mensagens recentes (últimos 30 dias) por canal incluído. Edições e
exclusões de mensagens (individuais, em massa ou por remoção de canal) atualizam ou apagam o índice
em tempo real. Desligar o recurso ou retirar um canal no painel apaga imediatamente as mensagens
correspondentes; as buscas sempre conferem se o solicitante e o bot têm `VIEW_CHANNEL` e
`MESSAGE_HISTORY` em cada canal. Todos os poderes conversacionais do servidor (emotes, busca
indexada, mensagens ricas, agendamentos, sorteios, painéis de cargos, inscrições, cargos cosméticos,
canais/eventos, auditoria/triagem e moderação) começam **desligados por padrão**.

### Painel administrativo e franquia de IA

O dashboard em `cyrene.expressopompom.com` usa login oficial do Discord com os escopos
`identify` e `guilds`. Recebe ID, nome e avatar da conta e informações mínimas dos servidores e
permissões necessárias à autorização; não pede e-mail. Tokens de acesso e refresh ficam somente
na memória do backend, sem envio ao navegador, gravação no banco ou inclusão em backups. O
navegador recebe um cookie de sessão exclusivo do subdomínio, protegido por HTTPS e inacessível
ao JavaScript. O site principal não consulta nem compartilha essa sessão.

A sessão vence após 30 minutos sem atividade ou, no máximo, oito horas depois do login; reiniciar
o backend também encerra as sessões. Sair do painel invalida a sessão no servidor. Isso não revoga
automaticamente a autorização do aplicativo na sua conta Discord. Permissões locais são
revalidadas em cada alteração; leituras podem reutilizar uma verificação por até 30 segundos.

Somente o proprietário ou quem tem a permissão real Administrador no Discord pode acessar a
configuração da própria guild, com a Cyrene presente. A permissão Gerenciar Servidor isolada não
basta. Administradores veem preferências, canais, consumo agregado e auditoria local, nunca
memórias privadas ou histórico de conversas pelo painel. Na tela **Moderação**, veem também, só
do próprio servidor, o histórico de ações, as advertências ativas, silenciamentos, banimentos e
restrições de acesso à IA, com nome, avatar e ID de quem recebeu e de quem aplicou. A busca de
pessoas consulta os membros do servidor no Discord e não é gravada. Por essa tela o administrador
pode remover uma advertência, tirar um silenciamento, desbanir e liberar o acesso à IA; cada uma
dessas ações fica registrada com o autor. O papel global, concedido apenas à
conta configurada pelo responsável, controla disponibilidade e franquias de IA e vê somente
identidade mínima do servidor, consumo agregado e auditoria dessas políticas. Ele não abre
configurações locais de terceiros. Participar do Expresso Pom-Pom não concede esse papel.

A **estimativa de jades** do `/infos jades` é uma só para todos os servidores e pode ser editada
no painel pelo papel global, por administradores do Expresso Pom-Pom e por quem tem lá o cargo
escolhido por esses administradores. Para saber se você tem esse cargo, o backend consulta seus
cargos no Expresso Pom-Pom pela API oficial do Discord, com o token do bot; a lista fica só na
sessão, por até 30 segundos, e não é gravada. Fica gravado o ID do cargo escolhido. Salvar a
estimativa registra autor, ação, data e resultado na auditoria do Expresso Pom-Pom. A agenda do
jogo usada na conta é dado público do jogo e não contém dado de pessoas.

Cada servidor recebe, por padrão, 200 mensagens de IA por mês, compartilhadas por todos os seus
usuários, canais e recursos. O Expresso Pom-Pom (`936506371879354388`) é ilimitado. Exceções dos
demais servidores dependem do operador global. Os [Termos](TERMOS.md) explicam a unidade de
consumo, reservas, renovação em São Paulo e limites contra abuso.

Recibos de franquia guardam IDs de evento, servidor, canal e eventual mensagem entregue, período,
tentativa, estado, datas e um hash técnico do primeiro conteúdo enviado para reconhecer entregas.
Não guardam o texto, prompts, respostas, cookies, tokens nem o ID do autor da solicitação. IDs e
hashes continuam sendo metadados técnicos; não são apresentados como dados necessariamente
anônimos. A reconciliação pode consultar uma janela limitada de mensagens do próprio bot no
Discord, sem copiar seu conteúdo para o recibo. A auditoria de configuração/política registra o
ID de quem fez a alteração, sem copiar o conteúdo privado alterado.

### Cards e tier lists montados no site

Em `expressopompom.com/hsr/cards/` e `expressopompom.com/hsr/tierlist/` você monta, sem login, um
card de build, um card de ascensão ou uma tier list. O rascunho (as escolhas e o nome opcional que
você digita para aparecer na tier list) fica só no armazenamento do seu navegador, não no bot; apagar
os dados do site no navegador apaga o rascunho.

Para desenhar a imagem, o navegador envia ao servidor da Cyrene (`cyrene.expressopompom.com`)
somente o que vai no card: as escolhas, o nome digitado e, se você enviar, a sua arte. O servidor
desenha, devolve a imagem e descarta tudo: nada disso é gravado no banco, em arquivo ou em backup, e a
arte passa apenas por um arquivo temporário apagado ao fim do desenho. O pedido não leva cookie, conta
do Discord ou identificação sua. Como em qualquer acesso pela internet, o endereço IP da conexão passa
pela Cloudflare e pelo servidor para entregar a resposta; o bot não o associa a você nem o guarda. O que
você monta no site não é publicado nem mostrado a outras pessoas, e guias e tier lists publicadas no
Discord não aparecem no site.

### Simulador e consulta de vitrine por UID no site

No simulador do site (`expressopompom.com/hsr/simulador/` e no modo **Meu UID** das páginas de
personagens), você pode importar a vitrine pública de uma conta sem fazer login. Para contornar o
bloqueio de CORS das APIs públicas do jogo, o navegador envia à rota `GET /api/hsr/uid/{uid}` em
`cyrene.expressopompom.com` **somente o UID público do jogo** informado por você.

O servidor consulta a vitrine pública do jogo (Enka.Network ou Mihomo) e devolve ao navegador apenas
a projeção pública dos personagens exibidos na vitrine. O retorno permanece **somente em cache
temporário na memória do servidor** por até **5 minutos** (com teto de 500 entradas em memória), e
UIDs não encontrados ou com vitrine indisponível ficam em cache negativo em memória por até
**60 segundos** (com teto de 1.000 entradas), sendo descartados ao vencer ou quando o servidor
reinicia. **Nada disso é gravado no banco de dados (`usuario`, `nota_build` ou qualquer outra tabela),
em arquivo ou em backup.**

O pedido não leva cookie, conta do Discord nem identificação sua, e o bot não grava o endereço IP em
banco nem em logs de perfil (como em qualquer acesso pela internet, o IP da conexão passa pela
Cloudflare e pelo servidor apenas para entregar a resposta). As builds importadas, presets e
simulações feitas no site ficam apenas no armazenamento local do seu navegador (`localStorage`);
apagar os dados do site no navegador remove tudo. Links de simulação compartilham apenas os
parâmetros serializados na própria URL, sem armazenamento no servidor.

### Memória manual por escopo

A memória manual passa a ser ligada a você e ao servidor em que foi escrita; DMs têm escopo
separado. O `/memoria` edita apenas o escopo atual. Em servidores, uma caixa de seleção (marcada por
padrão, desmarcável a qualquer momento no `/memoria`) permite que a Cyrene também lembre da sua
**memória manual daquele servidor** quando outro membro do mesmo servidor citar você em uma conversa
com ela. Essa opção não compartilha memórias de DM nem memórias aprendidas com quem citou você.
O provedor de IA pode processar essas memórias ao responder a você, conforme a seção 4.
Memórias manuais antigas, sem origem de
servidor identificável, ficam preservadas no perfil, mas isoladas da recuperação: não são
atribuídas automaticamente a nenhuma guild nem à DM. Você pode escrever uma nova memória no
escopo desejado; a exclusão do perfil remove também o texto antigo.

### Memórias aprendidas (recurso opcional)

Quando o responsável habilita a conversa com **Sign in with ChatGPT**, o bot pode aprender
preferências ou fatos pessoais úteis fornecidos por você nas próprias conversas com a Cyrene.
Quando o recurso está habilitado, a aprendizagem começa ligada por padrão; não exige ativação
manual inicial. Há até 20 entradas recuperáveis por escopo, com até 400 caracteres
cada. São registros separados da memória manual: conteúdo, chave do fato, seu ID Discord, escopo,
IDs da mensagem/canal de origem e datas. Não substituem o texto que você escreveu no `/memoria`.
Memórias de servidor só são usadas para você naquele servidor; DMs ficam separadas. A memória
manual também segue o escopo descrito acima. Não envie segredos; filtros não são
uma garantia de detecção de toda informação sensível.

Use `/memoria` para abrir a tela do escopo atual: ela mostra sua memória manual e as memórias
aprendidas já marcadas num seletor (desmarcar apaga a entrada; desmarcar todas limpa o escopo),
além de um campo opcional de correção (`chave: novo texto`) e da caixa para ligar ou desligar a
aprendizagem automática. A inspeção é privada. Limpar atua no escopo atual; desligar interrompe
novas gravações automáticas em todos os escopos, inclusive propostas em andamento, sem apagar as
entradas existentes. Elas continuam no contexto e nos controles de consulta, correção e exclusão;
para retirar uma memória do contexto, desmarque a entrada no seletor de `/memoria`.
Alterações invalidam propostas pendentes. `/apagar-meus-dados` remove as memórias, recibos e
preferências de aprendizagem, conforme as exceções gerais da seção 5.
Entradas expiram da recuperação após 30 dias sem atualização; o código prevê remoção na próxima
poda diária, sujeita a falha ou indisponibilidade. Os backups de rotina excluem as entradas e
os recibos, mas podem incluir a preferência de aprendizado no perfil. Veja as cópias integrais na seção 6.

Para impedir que uma mensagem antiga recrie fatos apagados, guardamos também recibos sem texto:
seu ID, escopo, ID do evento Discord, identificadores internos de tentativa/autorização e data.
O código prevê poda diária após 30 dias, exclusão dos backups de rotina e remoção com seu perfil.
Eventos anteriores ao início do processo, à criação do perfil ou com mais de 24 horas não geram
novas memórias, mesmo após apagar recibos. Retomar um evento parcial não autoriza novos efeitos.
Uma mensagem nova pode propor fatos novos. A aprendizagem pode ocorrer em conversa ou pergunta
sobre o jogo, mas usa somente sua mensagem original; não aprende de imagens, ferramentas ou terceiros.
Interpretação ambígua pode não ser gravada; filtros e IA não são garantias semânticas infalíveis.

## 2. Limites da coleta

- **Imagens usadas pela visão:** os bytes são processados em memória, sem gravação por essa
  função no banco do bot. A imagem pode vir de um anexo seu ou da mensagem à qual você responde
  e pode ser enviada ao provedor selecionado. A descrição extraída pode compor o contexto e uma
  troca guardada. Arte enviada para ilustrar uma guia no `/guia` é guardada como material da guia.
- **Seu status, seu jogo aberto, sua presença.** O bot nem recebe essa informação do Discord.
- **Senhas, e-mail, telefone, dados de pagamento, sua conta HoYoverse.** Nada disso é pedido para usar o bot. Se você escrever esses dados numa mensagem ou memória,
  eles podem ser processados e guardados conforme a função; não os envie. Seu UID do jogo é um número público de perfil, não é login.
- **Nada sobre você em DMs com outras pessoas.** Eu só enxergo minhas próprias DMs.

Os registros de diagnóstico comuns do bot não são destinados a guardar perguntas, fontes ou respostas completas. Para diagnosticar
consultas de equipes, podem registrar IDs de personagens e estados dos campos consultados; o verificador
pode registrar até três problemas validados de até 240 caracteres por revisão, com identificadores conhecidos
de conta e UID substituídos. Esses diagnósticos não incluem os identificadores conhecidos de dono ou UID.

Outros registros operacionais podem incluir nomes e IDs de servidores e nomes de canais.
O código em produção prevê um registro operacional de nível INFO ao processar uma exclusão
confirmada. Ele pode incluir seu ID do Discord e a quantidade de linhas afetadas. Essa informação
vem da análise do código. Não encontramos uma entrada desse tipo nos dois arquivos de log do bot
examinados em 23 de dezembro de 2026. O comando não apaga os registros operacionais.
Para solicitar a revisão desses registros, escreva para pompomnius@gmail.com.

**Servidores configurados para testes.** O operador realiza as baterias em seu servidor privado.
Em 23 de dezembro de 2026, a gravação de novos rastros estava desativada em produção.
Essa configuração não impede o envio de relatórios pelo comando de testes.
Com o registro de testes ativo, menções e respostas
de pessoas nesses servidores também podem ser registradas, mesmo fora de uma bateria automática.
Para verificar respostas e entregas, o operador pode guardar perguntas e respostas literais, IDs
de servidor, canal, autor e mensagens, horários, modelos, argumentos e resultados das ferramentas.
O comando de testes pode enviar por padrão relatórios, links de mensagens, resultados e rastros
de falhas ao repositório privado do bot no GitHub. O acesso aos canais depende das permissões
de cada servidor.

## 3. Por quanto tempo

- **Rastros de teste.** Por padrão, na primeira gravação do dia, o bot tenta remover arquivos
  diários com data anterior a 14 dias atrás. Sem novas gravações ou em caso de falha, podem
  permanecer por mais tempo. Os relatórios e o histórico do repositório de resultados não têm
  prazo automático de exclusão confirmado.
- **Boletins do jogo.** São mantidos sem prazo fixo. O bot atualiza ou remove a publicação ao
  receber o evento de edição ou exclusão do Discord.

- **Imagens de guias.** O bot pode manter a arte enviada no banco e copiar a arte e as guias
  renderizadas para arquivos no servidor. A rotina diária tenta remover do banco e do disco a arte
  sem referência em guias atualizadas nos últimos 30 dias. Não confirmamos prazo automático para
  apagar as imagens renderizadas ou os registros operacionais.
- **Conversas guardadas, caches de respostas, índice opt-in de histórico, ações pendentes e memórias aprendidas:** o código agenda uma poda diária dos
  registros com mais de 30 dias. Trocas, histórico indexado e ações pendentes usam a data de criação; memórias aprendidas, a última
  atualização; sessões encerradas, a data de encerramento (ou de início, se ela faltar). A linha
  de uma sessão ativa não entra nessa poda. Registros que passam do limite entre execuções
  aguardam a próxima; falha ou indisponibilidade pode atrasar a exclusão. Não é um máximo exato
  de 30 dias. A recuperação das memórias aprendidas deixa de usar entradas sem atualização há
  mais de 30 dias. Desligar a busca indexada ou remover o bot do servidor apaga o índice imediatamente.
- **Automações do servidor (avisos agendados, sorteios, inscrições de eventos, cargos temporários,
  ações temporárias, painéis de cargos e scripts personalizados):** avisos enviados/cancelados/falhos, sorteios encerrados/cancelados,
  inscrições encerradas/canceladas, cargos/ações temporárias já resolvidos, execuções concluídas/canceladas/falhas de scripts (`script_execucao`) e logs de execução (`script_log`) entram na poda diária
  após 30 dias do encerramento, resolução ou criação, e ficam fora dos backups de rotina. Definições de scripts (`script_servidor`), variáveis persistentes (`script_estado`, respeitando eventual expiração), itens ainda ativos e
  painéis de cargos permanecem até serem concluídos ou removidos; retirar a Cyrene do servidor apaga
  todos os registros de automação e scripts daquele servidor. No `/apagar-meus-dados`, scripts pessoais (`escopo = 'pessoal'`) são apagados, enquanto scripts de servidor (`escopo = 'servidor'`) têm o ID do criador anonimizado e são pausados automaticamente (caso nenhum administrador tenha assumido a autoria). Etapas opcionais de IA em scripts (`ai_decide` e `ai_transform`) podem enviar mensagens coletadas ao provedor de IA configurado, conforme a seção 4.
- **Perfil, UID, memória manual, notas e histórico de builds e preferências de aprendizagem:** ficam
  fora da poda diária de 30 dias. O comando de exclusão remove os dados vinculados ao seu perfil,
  conforme a seção 5.
- **Endgame lido da HoYoLAB:** fica enquanto o UID estiver vinculado com `/uid` e a temporada não
  tiver acabado há mais de 60 dias; em qualquer caso, nenhum registro passa de 120 dias desde a última
  leitura. Trocar o UID apaga os registros do antigo em até 15 minutos com o bot no ar (salvo se outra
  pessoa tiver o mesmo UID vinculado); o `/apagar-meus-dados` apaga na hora.
- **Resumo e Universos lidos da HoYoLAB:** só a última leitura de cada UID. Sai quando o UID deixa
  de estar vinculado (em até 15 minutos com o bot no ar, salvo se outra pessoa tiver o mesmo UID),
  depois de 30 dias sem leitura nova, quando a HoYoLAB responde que o histórico está fechado, ou na
  hora pelo `/apagar-meus-dados`. A lista de UIDs que a conta da Cyrene consultou em cada dia, sem
  ligação com quem pediu, fica no máximo 2 dias.
- **Advertências de moderação, registros de moderação e ações da Cyrene (`registro_acao_servidor`) e restrições de acesso à IA (`/acesso-ia`):** advertências e registros de moderação/ações não expiram automaticamente e restrições ativas de acesso à IA permanecem até o término da pausa ou a liberação pela equipe (ou a saída do bot do servidor). São registros de moderação e auditoria do servidor, incluem dados pessoais e não são apagados por `/apagar-meus-dados`. Pedidos sobre esses registros devem ser encaminhados pelo Contato. Já os **alertas de convivência da Cyrene** (`acesso_ia_alerta`) entram na poda diária de 30 dias, ficam fora dos backups de rotina e são removidos em `/apagar-meus-dados`.
- **Guias e tier lists publicadas:** o conteúdo fica no ar pra comunidade, mas perde o vínculo com
  você quando você apaga seus dados. Os registros de rascunhos não publicados são excluídos. As imagens têm prazos próprios, descritos acima.
- **Sessões e tokens do dashboard:** somente em memória; 30 minutos de inatividade, máximo de
  oito horas após o login, logout ou reinício do backend encerram a sessão.
- **Consulta de vitrine por UID no site (`GET /api/hsr/uid/{uid}`):** somente em memória, sem
  gravação em banco, arquivo ou backup — até 5 minutos para vitrines encontradas e até 60 segundos
  para UIDs não encontrados, descartados ao vencer ou ao reiniciar o backend. Builds e simulações
  importadas ficam apenas no `localStorage` do seu navegador até você apagá-los.
- **Auditoria:** o código prevê retenção de 90 dias para alterações locais e 365 dias para políticas
  globais de IA. Esses registros incluem o ID do administrador que fez a alteração.
- **Franquia de IA:** recibos técnicos já confirmados ou liberados são podados após 90 dias;
  reservas cuja entrega ficou incerta permanecem até reconciliação. Agregados mensais encerrados
  podem ser podados após 13 meses quando não restarem reservas nem recibos dependentes. A política
  global persiste, inclusive se o bot for removido e adicionado novamente. A poda depende da
  execução do backend e pode atrasar por falha ou indisponibilidade. Não se reconstrói consumo
  anterior à implantação desta contabilização.

## 4. Com quem isso é compartilhado

**Com ninguém, para fins comerciais. Nada é vendido, alugado ou usado pra publicidade.**

O que sai da minha infraestrutura, e só o necessário:

- **Discord** — porque é onde o bot vive.
- **GitHub** hospeda os relatórios privados de testes do bot. Eles podem incluir perguntas,
  respostas, links de mensagens e identificadores para investigar falhas. Remover uma cópia
  local mantém o repositório e seu histórico intactos.
- **Enka.Network e Mihomo** (serviços públicos de vitrine de HSR) — recebem **o UID do jogo** quando
  você roda `/build` ou `/perfil` (e outros comandos de avaliação de vitrine) ou quando consulta uma
  vitrine pelo simulador do site (`GET /api/hsr/uid/{uid}`). Nada do seu Discord vai junto.
- **HoYoLAB** (HoYoverse) — o bot consulta **o UID do jogo** no histórico de batalha da HoYoLAB,
  usando uma conta da própria Cyrene, não a sua, em dois momentos: quando o seu `/perfil` ou o seu
  `/endgame` é aberto (por você ou por alguém que pediu o seu, inclusive pelos botões de página) e numa varredura
  automática que passa por **todo UID vinculado com `/uid`**, um por vez, em geral uma vez a cada
  3 dias ou mais por UID. Só funciona se você deixou o histórico público nas configurações da HoYoLAB.
  O que foi lido (as estrelas da Memória do Caos, Pura Ficção, Sombra Apocalíptica e Arbitragem de
  Anomalias e os times de cada lado) fica na memória do bot por até 6 horas. No `/perfil` o bot também
  lê o resumo do histórico (dias ativos, baús abertos e o brasão do rank da Arbitragem) e, quando
  alguém abre a página dos Universos, o seu progresso nos modos do Universo; isso fica na memória por
  até 24 horas, e a última leitura completa de cada UID vai pro banco (seções 1 e 3). Se a HoYoLAB
  não puder ser consultada (limite diário, captcha, fora do ar), o card mostra essa leitura guardada
  com a data dela. Histórico fechado não usa a leitura guardada e ainda a apaga. O `/endgame` mostra num
  card, **no canal onde foi pedido e pra quem estiver nele**, o último andar que você fez em cada modo
  (e os Cavalos e o Rei da Arbitragem): os times com personagens e eidolons, as estrelas, os ciclos
  ou pontos e o buff, junto com o seu nome no servidor e o seu UID. Qualquer membro pode pedir o
  `/endgame` de quem tem UID vinculado, como já acontece com o `/perfil`. **Do ciclo em cartaz, o bot grava em banco**,
  por UID e por lado jogado, o time usado (personagens e eidolons), os ciclos ou pontos, as estrelas
  e o buff escolhido, e a data da última consulta ao seu UID com o resultado (lido, fechado, fora do
  ar ou servidor não suportado). Isso serve pra calcular as médias de ciclos e pontos e os times
  usados, somando **todos os servidores do Discord onde a Cyrene está**, que ela mostra quando alguém
  pergunta sobre o fim de jogo em qualquer um deles ou em DM com ela. Um lado, um time ou um recorte só aparece com
  3 jogadores ou mais (e com 0 ou 3 ou mais fora dele), e nunca com o seu nome ou UID. Isso reduz, mas
  **não garante**, que alguém descubra o seu resultado: as médias mudam quando um UID novo é lido, e
  quem comparar respostas antes e depois pode chegar perto da sua nota. O dado de origem é o mesmo
  que qualquer pessoa vê no seu histórico público da HoYoLAB. Fechar o histórico faz o bot parar de
  receber dados novos (ele ainda tenta consultar o UID de tempos em tempos e recebe "fechado"), mas
  não apaga o que já foi gravado. Trocar o `/uid` apaga os registros do UID antigo em até 15 minutos
  com o bot no ar, a menos que outra pessoa tenha o mesmo UID vinculado. O `/apagar-meus-dados` apaga
  na hora; uma leitura que estiver em andamento nesse instante é descartada em até 15 minutos, e se
  outra pessoa mantiver o mesmo UID vinculado, ele volta a ser lido. O card publicado no
  Discord, com as estrelas desenhadas e descritas no texto alternativo da imagem, fica lá como
  qualquer mensagem. Pra que ninguém gaste sozinho o limite diário da conta da Cyrene, o bot também
  anota na memória, até a virada do dia (UTC), quais UIDs cada membro fez consultar (no máximo três
  novos por dia); isso não vai pro banco. Já a lista de UIDs que a conta da Cyrene consultou no dia,
  sem dizer quem pediu, vai pro banco por até 2 dias, pra que um reinício do bot não zere essa conta.
  O bot nunca pede login, senha ou cookie da sua conta.
- **Buscadores** — quando eu não sei responder algo sobre o jogo com o que tenho, uma busca sobre
  **o assunto da pergunta** é enviada, através de uma instância própria de metabusca, a mecanismos
  de busca públicos. Vai o assunto pesquisado, não sua identidade.
- **Serviços de dados do jogo** (calendário de eventos, imagens de personagens) — recebem só o
  pedido do dado; nenhum dado seu.

**A IA pode usar processamento local ou provedores externos, conforme a configuração da instância.**
O responsável informa que alterna provedores durante testes e operação e avalia frequentemente
o bot com ChatGPT/Luna. A Cyrene pode enviar mensagens e contexto necessário a diferentes
provedores para gerar respostas e avaliar o funcionamento do bot em testes de modelos. Testar
essas respostas é diferente de o provedor usar o conteúdo para treinar ou melhorar seus modelos.

O código suporta processamento local (Ollama e llama.cpp) e provedores externos opcionais
(assinatura ChatGPT via Sign in with ChatGPT, API da OpenAI por chave, API Gemini do Google via
Google AI Studio por chave e API Claude da Anthropic),
conforme a configuração da instância. As integrações de geração de respostas por chave da OpenAI e do Google
são separadas da assinatura ChatGPT. Os pedidos de geração pelas APIs Responses e Gemini Interactions
usam `store: false` e essas integrações não habilitam aprendizagem automática de memórias.
Os pedidos ao Gemini Decisions
para participação espontânea e reações são separados dos pedidos de geração de respostas e
não enviam a opção `store: false`. Não garantimos ausência de retenção ou registros no provedor.
Não há roteador externo separado via Vercel AI Gateway.

Se um provedor externo de geração for habilitado pelo responsável, ele
poderá receber a pergunta, o histórico e o contexto necessário à resposta, inclusive os recortes
de terceiros da seção 1 e memórias do autor; o slot de visão também poderá enviar a imagem endereçada ao bot. Não envie
segredos ou informações sensíveis ao bot. Consulte o responsável para saber a configuração ativa.

Com **Sign in with ChatGPT**, a OpenAI pode receber as instruções da Cyrene, o contexto da
conversa (inclusive os recortes de terceiros descritos na seção 1), memórias manuais e aprendidas
do autor, resultados de ferramentas necessários e imagens anexadas
quando a visão está habilitada. A conta ChatGPT
do operador serve para autorizar a assinatura, não para importar conversas, memórias pessoais,
perfil ou sessões de outros agentes. `store: false` não garante ausência de retenção ou logs no
provedor. A ativação depende de decisão do responsável e aviso à comunidade, não do simples deploy.

No fluxo de mensagens examinado, não foi encontrada coleta automática para treinamento. Existem
ferramentas de treino local que exigem dados fornecidos separadamente e confirmação explícita de
quem as executa; isso não comprova quais dados foram usados fora desse fluxo. Não há aqui garantia
sobre treinamento ou retenção de terceiros. O processamento, os prazos de retenção e a
localização dos dados nos serviços externos dependem das condições desses provedores; a regra
local de 30 dias e o comando de exclusão não são uma garantia sobre cópias de terceiros. Para
informações ou pedidos relativos a esse processamento, use o [Contato](#contato).

### OpenAI: melhoria de modelos e retenção

Segundo a documentação oficial, conteúdo elegível de ChatGPT/Codex pessoal pode ser usado para
melhoria conforme os controles da conta. Os controles de treinamento do ChatGPT aplicam-se ao
Codex. Isso não comprova treinamento com mensagens específicas da Cyrene.
([Codex com plano ChatGPT](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan))

O responsável informou que a conta usada é **ChatGPT Plus pessoal**, que **Improve the model for
everyone** estava ligado e que o desativou, com confirmação em **6 de outubro de 2026, às 19:09 UTC**.
Segundo as regras oficiais, após o opt-out novas conversas ChatGPT e tarefas Codex não são usadas
para treinamento, ressalvado o feedback voluntário descrito abaixo. Essa confirmação não demonstra
se conteúdo anterior foi usado, não apaga o histórico nem desfaz eventual uso anterior.
**Include environments** controla contexto adicional separadamente e ainda precisa ser confirmado.
O opt-out desta conta não se estende automaticamente a outros provedores ou contas usados no futuro;
cada configuração exige avaliação própria.
([Controles de dados](https://help.openai.com/en/articles/7730893-data-controls-in-chatgpt))

Business, Enterprise, Edu e API não usam entradas/saídas para melhorar modelos por padrão, com
regras próprias. Feedback voluntário enviado à OpenAI pode permitir uso da conversa associada
mesmo após opt-out.
([Uso de dados para melhoria](https://help.openai.com/en/articles/5722486-how-your-data-is-used-to-improve-model-performance))

**Sem treinamento não significa retenção zero.** A retenção depende do serviço, configuração e
políticas aplicáveis. Não atribuímos ao acesso OAuth do bot prazos da API nem regras de Temporary
Chat sem confirmar sua aplicabilidade.
([Retenção no ChatGPT](https://help.openai.com/en/articles/8983778-chat-and-file-retention-in-chatgpt),
[Dados na API](https://developers.openai.com/api/docs/guides/your-data))

Ainda não confirmamos todas as condições aplicáveis ao acesso OAuth do bot nem os controles adicionais, inclusive **Include environments**, quando aplicável. Informar uma
possibilidade de treinamento não concede permissão para usar
conteúdo do Discord nem declara conformidade com as políticas do Discord ou do provedor.

## 5. Seus direitos

Pela LGPD (Lei 13.709/2018) você pode pedir acesso, correção, exclusão ou informação sobre o uso dos
seus dados. Na prática, sem pedir nada a ninguém:

| Você quer | Comando |
|---|---|
| Ver ou trocar o que eu lembro de você | `/memoria` |
| Trocar ou tirar seu UID do jogo | `/uid` |
| Excluir dados vinculados ao seu perfil, com as exceções abaixo | `/apagar-meus-dados` e confirmação no formulário |

`/apagar-meus-dados` abre um formulário com a prévia e uma caixa de confirmação. Sem marcar a
caixa, nada é apagado. Confirmando, a exclusão não tem desfazer: remove perfil, nome guardado, UID,
memória manual e aprendida, preferências e recibos de aprendizagem, sessões e trocas vinculadas,
mensagens suas no índice opt-in de histórico do servidor, ações pendentes que você solicitou,
registros e participações suas em automações do servidor (avisos agendados, sorteios, painéis de cargos,
inscrições de eventos, cargos e ações temporárias), alertas de convivência da Cyrene,
notas e histórico de builds, o endgame, o resumo e os Universos lidos da HoYoLAB pro seu UID
(inclusive o de quem divide o mesmo UID com você) e seus rascunhos. Guias e tier lists publicadas são anonimizadas;
advertências de moderação, registros de moderação/ações da Cyrene (`registro_acao_servidor`) e restrições ativas de acesso à IA permanecem. O comando não limpa os caches de imagens das guias nem outros caches sem vínculo direto com o perfil. Veja os prazos na seção 3. O comando não
apaga mensagens do Discord, boletins, registros operacionais, rastros ou relatórios de teste, cópias mantidas por
terceiros ou backups já existentes. Para pedir a revisão desses registros, use o [Contato](#contato). Também
não zera o consumo do servidor, nem remove seus recibos técnicos ou a auditoria de ações
administrativas; esses registros seguem os prazos da seção 3. Para pedidos sobre eles, use o Contato.

Pra qualquer outro pedido — inclusive uma cópia dos seus dados — use o [Contato](#contato). Respondo
em até 7 dias.

Para impedir novas memórias aprendidas, desmarque
a caixa de aprendizado automático em `/memoria` e desmarque as entradas que não quer no contexto. Parar de mencionar
o bot não impede a leitura de seus textos em recortes solicitados por outras pessoas. A administração
pode desligar a IA no servidor com `/ia`, bloquear canais com `/permissoes` e desligar cada ação por
canal no painel. Para outros pedidos
ou oposição ao uso de seus dados, use o Contato.

## 6. Segurança e onde os dados ficam

O banco de dados fica em um servidor privado na Alemanha, com acesso administrativo autenticado.
Em 23 de dezembro de 2026, verificamos que o PostgreSQL, a área de troca do servidor, os novos
backups automáticos e o log atual do bot usam um volume cifrado com LUKS2. O bot está configurado
para gravar novos diagnósticos de testes e caches de guias nesse mesmo volume. Antes da migração,
parte dos backups, logs, arquivos de teste e caches ficava fora desse volume. Não conseguimos confirmar a criptografia em repouso de todos
os arquivos antigos, registros do sistema ou cópias mantidas por terceiros.

**Backups de rotina** ajudam a recuperar o serviço. Eles excluem o conteúdo de sessões e trocas
de conversa, cache de respostas e respostas paginadas, memórias aprendidas e seus recibos,
memórias manuais por escopo, índices de lore e de histórico opcional do servidor, confirmações
pendentes, avisos agendados, sorteios e participações, inscrições e participantes de eventos,
cargos temporários e ações temporárias. Podem incluir IDs do Discord, perfis e memórias antigas
do perfil, notas, guias, tier lists, advertências, registros de moderação e ações da Cyrene (`registro_acao_servidor`), boletins, configurações, contadores, recibos
de franquia, auditorias e painéis de cargos.

A rotação tenta manter até 14 arquivos de rotina no servidor e sete no Mac do operador.
Esses números indicam quantidades de arquivos, sem prazo fixo de exclusão. O servidor confere
as datas dos nomes dos arquivos com a ordem de modificação. Datas incoerentes podem interromper
a rotação e deixar arquivos extras. Confirmamos o FileVault e a criptografia do volume onde
ficavam as cópias examinadas no Mac. Uma transferência agendada pode falhar.

**Arquivos de recuperação** ficam separados. Uma cópia integral do banco pode incluir os registros
excluídos da rotina acima. Também preservamos backups antigos, logs, rastros de teste, relatórios
e imagens em cache em armazenamento cifrado para recuperação em caso de falha na migração.
O comando de exclusão do bot não altera esses arquivos nem os backups existentes. Eles podem
conter dados já apagados por mais de 30 dias. Não há prazo automático confirmado para excluir
os arquivos da migração. Para solicitar revisão ou exclusão, escreva para pompomnius@gmail.com.

Os rastros e relatórios de teste ficam separados do banco. As sessões e os tokens OAuth do
Discord usados no painel ficam em memória.

Nenhum sistema é perfeito, e eu não posso prometer segurança absoluta. As funções de contexto
podem processar dados de pessoas que não chamaram o bot, conforme a seção 1.
Os limites do papel global são impostos pela aplicação; quem controla a infraestrutura ou
credenciais administrativas do banco continua tecnicamente capaz de acessar dados e alterar o
sistema. O painel não oferece atalhos para esse acesso.

## 7. Menores de idade

O Discord exige 13 anos, ou mais, conforme o país. Este bot segue a mesma regra e não é dirigido a
crianças. Se souber de dados de uma criança guardados aqui, me avise pelo [Contato](#contato) e eu
apago.

## 8. Mudanças nesta política

Mudanças ficam registradas no histórico deste repositório, com data. Se alguma delas mudar de
verdade o que é guardado, por quanto tempo ou com quais provedores é compartilhado, aviso no servidor de suporte antes de valer.

## Contato

- Servidor de suporte: https://discord.gg/pompom
- E-mail: pompomnius@gmail.com

---
---

# Privacy Policy — CyreneBot

**Last updated: January 2, 2027.** *(Portuguese is the version written for the bot's users; this
English translation says the same things.)*

CyreneBot is a Discord bot about the game Honkai: Star Rail. This page explains what it stores about
you, for how long, who it is shared with, and how to request deletion and which records remain.

**Data controller:** Heitor Oliveira Ramos — see [Contact](#contact).
The rules for using the bot are in the [Terms of Service](TERMOS.md).

## 1. What is stored, and why

| What | When it is collected | What for |
|---|---|---|
| Your Discord user ID and current display name | The first time you talk to the bot or use a command | It is what ties everything together: your score, your memory, your UID. The name is so the bot can address you by name |
| The text you write in `/memoria`, your ID and its server or DM scope | Only when you open `/memoria` and write something | Remembering you in that scope without bringing memory from another server or DM. It is free-form: you decide what goes there |
| Your in-game UID (`/uid`) | Only when you run `/uid` | Fetching your public in-game showcase for `/build`, `/perfil` and `/rank`, and, if your HoYoLAB battle chronicle is public, your endgame for `/perfil` and `/endgame` and for the averages across Cyrene users (section 4) |
| Your personal language preference (`/preferences`) | Only when you pick a language in `/preferences` | Replying in your chosen language in private commands, forms, and DMs; deleted immediately by `/delete-my-data` (`/apagar-meus-dados`) |
| Endgame for your UID read from HoYoLAB: teams, eidolons, cycles or points, stars, buff, and when it was last looked up | When your `/perfil` or `/endgame` is opened and in an automatic sweep of every linked UID, with no action from you, if the chronicle is public | The `/endgame` card with your teams, and average cycles and points and teams used, across Cyrene users (section 4) |
| Summary and Universes for your UID read from HoYoLAB: active days, chests opened, the Anomaly Arbitration rank badge and progress in the Universe modes (Divergent, Simulated, Swarm Disaster, Gold and Gears and Unknowable Domain), with the date it was read | When your `/perfil` is opened (the Universes only when someone opens their page), if the chronicle is public | Showing them on the `/perfil` card. Only the latest reading per UID is kept, so the card can keep showing the numbers, with their date, when HoYoLAB cannot be queried (section 4) |
| The content of messages you address to the bot | An @mention or a reply to one of the bot's messages | Understanding and answering the question |
| Factual game evidence and sources | When an eligible HSR query finds reusable information | An evidence cache, without sharing the personalized answer. Old answer entries are no longer used and follow section 3 pruning |
| Your build scores, in-game nickname, and each showcased character's build as it was when last seen: level, eidolon, light cone, relics, stats and the outfit they wear | When you, or someone pointing at you, runs `/build` or `/perfil`, and when the bot owner re-reads the showcases of all linked UIDs at once | Drawing the card (with the art of the outfit worn) and the `/rank` leaderboard; recalculating your score when the rating weights change; rating on `/build` a character that has left the showcase (the saved build stays visible to anyone who runs `/build` on you, with the date it was seen); and telling the AI which characters the account has, with eidolon and light cone, when it suggests teams |
| Guides (`/guia`) and tier lists (`/tierlist`) you write, including art you upload yourself | While you use those commands | It is the content you are creating; it stays linked to you so you can edit it and resume it |
| Moderation warnings (`/avisar`) | When a server moderator warns you | That server's moderation history. It also records which moderator issued it |
| Moderation and Cyrene action logs (`registro_acao_servidor`) | When Cyrene performs a moderation or server action (slash commands, confirmed chat actions, dashboard actions, automated scripts, or system expirations) or receives external Discord moderation events (timeout, timeout removal, ban, unban, and kick) | Server auditing, permission-gated AI history queries, and windowed counts in automated server scripts. Stores server, target, moderator, channel, and role IDs, action type, origin, duration, count, reason, short summary, and timestamp — never raw chat message content. Server administrators can read these records on the dashboard's Moderation screen. Actions executed by Cyrene may also be posted to the log channels the server chooses, which can differ for punishments, routine actions, scripts, and problems |
| AI access restrictions (`/ai-access`) and Cyrene coexistence alerts | When a server administrator or dashboard-authorized role pauses/blocks your AI access in that server, or when Cyrene logs a warning/alert to the configured server channel (server/user/channel/message IDs, category and short summary) | Enforce active AI access restrictions in that server and notify staff in plain text with a link to the original message. Alert records are pruned after 30 days, deleted by `/delete-my-data` and excluded from routine backups; active restrictions follow the same rule as moderation warnings |
| Discord identity, servers, permissions, dashboard session and OAuth tokens | When you sign in to the dashboard with Discord | Confirm which servers you may administer; tokens stay only in backend memory |
| Per-server Cyrene preferences, conversational server powers and change audits | When an administrator configures the bot through Discord or the dashboard, or confirms an AI server action | Apply configuration and record actor, server, action, time and outcome, without copying rules, messages or secrets into the audit |
| Opt-in server history index (visible text, attachment summary, author, channel and timestamp — 30-day rolling window) | Only when a server administrator explicitly enables "Indexed history search" in the dashboard (`cyrene.expressopompom.com`) for allowed channels | Enable conversational history search respecting channel read permissions (`VIEW_CHANNEL` + `MESSAGE_HISTORY`). Synced on edits/deletes, pruned at 30 days, purged immediately when disabled or a channel is removed, deleted per author by `/apagar-meus-dados`, and excluded from routine backups (see section 6 for full copies) |
| Pending AI confirmation actions (type, summary, reason, requester, server, channel and, when available, message IDs. Parameters can include role IDs and the IDs of affected members) | When someone authorized requests a change or moderation action in chat | Show the confirmation and recheck permissions. The confirmation window lasts 10 minutes. Records are scheduled for daily pruning after 30 days and excluded from routine backups (section 6). `/delete-my-data` removes actions you requested. If someone else requested the action, use [Contact](#contact) to request review |
| Server automations (scheduled/recurring notices, giveaways and entrants, role panels, event signups and participants, temporary roles and temporary actions `acao_temporaria` — including deferred timed queries such as personal DM queries and pre-confirmed timed actions/permission reverts — guild/channel/message/user IDs, text/embed payload, role/permission rules and schedules) | Only when a server administrator enables the corresponding power in the dashboard (`cyrene.expressopompom.com`) and an authorized member creates an automation or a user clicks to participate | Deliver scheduled notices and timed queries/tasks, run giveaways, event signups, self-service role panels, and expire/revert temporary roles, permissions, and actions. Completed/resolved rows (including `acao_temporaria`) are pruned 30 days after resolution (role panels stay while active on the server); purged when the bot leaves the server, removable per user via `/apagar-meus-dados`, and excluded from routine backups (role panels may be included in routine backups). See section 6 for exclusions and full copies |
| AI policy, aggregate usage and technical request receipts | When AI is requested or the operator changes a policy | Enforce allowances, prevent duplicate accounting and reconcile deliveries, without storing conversation content in these records |

The public game catalog (characters, relics, banners, materials) is not a user profile.
Public third-party statistics from LvlUrArti/MocData are stored anonymously: individual runs and builds for the three most recent phases and historical aggregates, linked only by the source's anonymous counter, with no link to Discord accounts or in-game UIDs.

### Reading Discord context

The bot requests message content access (`MESSAGE_CONTENT`) and member information
(`GUILD_MEMBERS`), but not presence (`GUILD_PRESENCES`). Technical access does not mean the entire
history is stored: messages not addressed to the bot can be read for specific context requests.

`/contexto-do-canal` fetches the latest 50 messages by default (configurable from 1 to 100).
The excerpt sent to the configured model includes author name and ID, timestamp, link and visible
text, with up to 2,000 text characters per message and a 20,000-character excerpt budget.
In a server, the requester must be able to view the channel and read its history. `/permissoes`
rules and the dashboard's per-channel command rules also apply; use is allowed unless a block is configured. The summary is ephemeral, visible
only to the requester, and this feature does not save the fetched history in the bot's database.

A response may also fetch up to 10 recent channel messages to understand the surrounding
conversation, on demand and with the requester's reading permissions checked. This context can
include third-party speech and be sent to the model. Information about mentioned members, such as
names, roles, join/account-creation dates, and their server manual memory (when enabled for sharing
by that member), as well as information about visible channels and the server can also form context.
Server `/rank` checks server membership and nicknames for IDs that already
have build scores. This lookup does not enumerate all members.

To list role holders, compare two roles or count used and empty roles, Cyrene may request the full
server member list from Discord, including people who have never interacted with the bot.
Recent-join screening can also request this list when enabled by an administrator and requested
by an authorized member. Cyrene checks member IDs and roles, plus join and account creation dates
for screening. Results can include names, IDs and counts, go to the configured model and appear
in the channel reply. This lookup does not create a permanent server directory. Replies and test
records have separate retention rules (sections 2 and 3).

In designated Expresso Pom-Pom announcement channels, Cyrene uses published game announcements
to answer HSR questions. It stores text and embed text fields, channel, message and reference IDs,
link, date, source and category. This collection has no author ID field, but text can identify people.

If a server administrator explicitly enables **Recent channel conversation context** in the dashboard
(`cyrene.expressopompom.com`), the bot keeps **strictly in RAM** (never written to the database or
backups) an ephemeral buffer of up to 80 recent messages (30-minute TTL) from channels where it
replies and where context has not been turned off, never from channels muted in `/permissoes`,
synced on edits, deletions, channel removal, and server leave. Turning off context or replies for a
channel in the dashboard deletes that channel's excerpt immediately. This excerpt is attached
only when a mention references the surrounding conversation (standalone HSR questions receive no
ambient chat) and always verifies `VIEW_CHANNEL` and `MESSAGE_HISTORY`. In long reply chains, the
bot may share conversational thread state across participants in RAM (up to 2 hours, while keeping
UIDs and learned memories strictly isolated per caller) and compact older turns in the background
using the configured compaction model.

When someone asks in chat for an action, a search or information about a member named only by name
(for example, muting someone, searching one author's messages or asking who they are), the bot asks
Discord for members whose name starts that way and, to see who is part of the conversation, reads
the latest 100 messages of the current channel. From those messages it uses only who wrote, when,
and who was mentioned, not the text; this read happens only if the requester can read the channel
history. If the name is not enough to tell who is meant, the display name, username, ID and time
since they last spoke of the candidates (up to 5) or, with none, of up to 20 recent people in the
channel are sent to the configured model. This lookup writes nothing to the database.

**The requester's reading permission is not individual consent from the authors.** Not mentioning
the bot does not prevent these context reads.

**Per-channel control.** In the dashboard, administrators turn each action on or off separately in
each channel: replying, joining in, reacting, commands, server scripts, recent context and history.
Turning off replies alone does not stop the reading done by the other actions still on there. Muting
a channel in `/permissoes` or in the dashboard turns all of them off at once, except server scripts,
which have their own per-channel switch in the dashboard.

**Per-channel spontaneous chat participation (dashboard opt-in).** If a server administrator explicitly enables **Spontaneous chat** in the dashboard (`cyrene.expressopompom.com` → **Features & powers**) and selects the allowed channels — completely separate from automatic reactions and server emotes in replies (`emotes_leitura`), and always excluding channels muted in `/permissoes` — the bot maintains **strictly in RAM** (never written to the database or backups) an ephemeral buffer of the latest 25 messages (30-minute TTL) for those channels, synced in real time on edits, deletions, channel removal, server leave, or dashboard config changes. Administrators choose a frequency preset (`baixa`, `normal`, `alta`, or `personalizada` with fine-grained sampling chance, per-channel cooldown, and daily reply cap) and decide whether unpinged `"Cyrene"` name calls are enabled, which only applies in channels where it replies. When the configured sampling/frequency triggers, the recent RAM excerpt is sent to the configured decision model (Google's Gemini Decisions API, section 4) to evaluate whether someone addressed Cyrene without an `@mention` (when enabled) or whether there is a light, natural opening for a brief comment (vetoing serious vents, arguments, private conversations, and moderation topics). In active (`live`) mode, if approved, that RAM excerpt is sent to the configured voice AI provider to generate a short reply in the channel, **without** triggering automatic memory learning or server-management/moderation tools. In shadow mode, the bot posts nothing in the monitored channel and may send only the calibration verdict (scores, short preview, and jump link) to the operator's testing channel. This feature defaults to **OFF** on every server.

**Automatic reactions (per-server dashboard opt-in).** Independent from **Server emotes & stickers in replies** (`emotes_leitura`) and spontaneous chat, and always excluding channels muted in `/permissoes`. When a server administrator enables **Automatic reactions** in the dashboard (`cyrene.expressopompom.com` → **Features & powers**), they can choose the channel mode (all channels except excluded ones, or only included channels), sampling chance (0%–100%), per-channel and per-user cooldowns, and daily cap per server (default 1,500/day, range 0–5,000). To decide whether to react with emoji or server emotes, the bot keeps **strictly in RAM** an ephemeral buffer of the latest 12 messages (20-minute TTL) per eligible channel — purged immediately when the feature is turned off, a channel is removed/excluded/muted, or the bot leaves the server — and may send the channel name, display names, and recent excerpts to Google's Gemini Decisions API, including messages from people who did not mention the bot. In channels where it does not reply, messages that mention it may also be evaluated for a reaction. The bot may log the channel and decision outcome operationally. In shadow mode, instead of reacting, it may send a preview, author name, and message link to the configured reporting channel. This feature defaults to **OFF** on new servers (servers that already had `emotes_leitura` enabled before decoupling keep existing behavior until adjusted in the dashboard).

If a server administrator explicitly enables **Indexed history search (30 days)** in the dashboard
(`cyrene.expressopompom.com`), the bot maintains a rolling text index of messages in the chosen
channels (always excluding channels muted in `/permissoes`), including a rate-limited background
backfill of up to 1,000 recent messages (last 30 days) per included channel. Message edits and
deletions (single, bulk or channel deletion) update or remove entries in real time. Turning the
feature off or excluding a channel purges the corresponding rows immediately; every search checks
that both the requester and the bot hold `VIEW_CHANNEL` and `MESSAGE_HISTORY` on each channel.
All conversational server powers (emotes, indexed search, rich messages, schedules, giveaways,
role panels, signups, cosmetic roles, channels/events, moderation audit/triage and moderation)
default to **OFF**.

### Administrative dashboard and AI allowance

The dashboard at `cyrene.expressopompom.com` uses official Discord login with the
`identify` and `guilds` scopes. It receives account ID, name and avatar, plus minimal server and
permission information needed for authorization; it does not request email. Access and refresh
tokens stay only in backend memory, without being sent to the browser, stored in the database or
included in backups. The browser receives an HTTPS-protected session cookie exclusive to the
subdomain and inaccessible to JavaScript. The main site does not query or share that session.

Sessions expire after 30 minutes of inactivity or at most eight hours after login; restarting the
backend also ends sessions. Signing out invalidates the server-side session. This does not
automatically revoke the application's authorization in your Discord account. Local permissions
are rechecked for every change; reads may reuse a verification for up to 30 seconds.

Only the owner or someone with the actual Discord Administrator permission may access their
guild's configuration, while Cyrene is present. Manage Server alone is insufficient.
Administrators see preferences, channels, aggregate usage and local audits, never private memories
or conversation histories through the dashboard. On the **Moderation** screen they also see, for
their own server only, the action history, active warnings, timeouts, bans and AI access
restrictions, with the name, avatar and ID of who received and who applied them. People search
queries the server's members on Discord and is not stored. From that screen an administrator can
remove a warning, lift a timeout, unban, and restore AI access; each of these actions is recorded
with its author. The global role, granted only to the account
configured by the operator, controls AI availability and allowances and sees only minimal server
identity, aggregate usage and policy audits. It does not open other servers' local configurations.
Membership in Expresso Pom-Pom does not grant that role.

The **Stellar Jade estimate** behind `/infos jades` is shared by every server and can be edited in
the dashboard by the global role, by Expresso Pom-Pom administrators, and by members holding the
role those administrators choose. To check that role, the backend reads your roles in Expresso
Pom-Pom through the official Discord API with the bot token; the list is kept only in the session,
for up to 30 seconds, and is not stored. The chosen role ID is stored. Saving the estimate records
author, action, date and result in Expresso Pom-Pom's audit log. The game calendar used for the
estimate is public game data and contains no personal data.

Each server receives 200 AI messages per month by default, shared by all its users, channels and
features. Expresso Pom-Pom (`936506371879354388`) is unlimited. Exceptions for other servers require
the global operator. The [Terms](TERMOS.md) explain the accounting unit, reservations, renewal in
São Paulo and anti-abuse limits.

Allowance receipts retain event, server, channel and any delivered message IDs, period, attempt,
state, timestamps and a technical hash of the first sent content to recognize deliveries. They
do not retain message text, prompts, answers, cookies, tokens or the request author's ID. IDs and
hashes are still technical metadata, not necessarily anonymous data. Reconciliation may inspect
a limited window of the bot's own Discord messages, without copying their content into the
receipt. Configuration/policy audits record the changing administrator's ID without copying
the private content changed.

### Cards and tier lists built on the website

At `expressopompom.com/hsr/cards/` and `expressopompom.com/hsr/tierlist/` you can build a build card,
an ascension card or a tier list without logging in. The draft (your choices and the optional name you
type to appear on the tier list) stays only in your browser's storage, not in the bot; clearing the
site's data in your browser deletes it.

To draw the image, the browser sends the Cyrene server (`cyrene.expressopompom.com`) only what goes on
the card: your choices, the name you typed and, if you upload one, your art. The server draws, returns
the image and discards everything: none of it is written to the database, to a file or to a backup, and
the art only passes through a temporary file deleted when the drawing ends. The request carries no
cookie, no Discord account and nothing that identifies you. As with any access over the internet, the
connection's IP address passes through Cloudflare and the server to deliver the response; the bot does
not link it to you or store it. What you build on the website is not published or shown to anyone else,
and guides and tier lists published on Discord do not appear on the website.

### Simulator and in-game UID showcase lookup on the website

In the website simulator (`expressopompom.com/hsr/simulador/` and the **Meu UID** mode on character
pages), you can import an account's public showcase without logging in. To work around browser CORS
restrictions on the game's public showcase APIs, the browser sends **only the public in-game UID**
you enter to `GET /api/hsr/uid/{uid}` at `cyrene.expressopompom.com`.

The server queries the public in-game showcase (Enka.Network or Mihomo) and returns only the public
projection of the showcased characters to your browser. The response is kept **only in a transient
in-memory cache** on the server for up to **5 minutes** (capped at 500 entries in RAM), and
not-found or unavailable UIDs are kept in an in-memory negative cache for up to **60 seconds**
(capped at 1,000 entries); both are discarded on expiration or server restart. **Nothing from these
requests is written to the database (`usuario`, `nota_build`, or any other table), to a file, or to
a backup.**

The request carries no cookie, no Discord account and nothing that identifies you, and the bot does
not log or store your IP address in databases or profile logs (as with any access over the internet,
the connection's IP address passes through Cloudflare and the server only to deliver the response).
Imported builds, presets and simulations live only in your browser's `localStorage`; clearing the
site's data in your browser deletes them. Shared simulation links carry only parameters serialized
in the URL itself, with zero server-side storage.

### Manual memory by scope

Manual memory becomes linked to you and the server where it was written; DMs have a separate
scope. `/memoria` edits only the current scope. Inside servers, a checkbox (enabled by default and
toggleable anytime in `/memoria`) lets Cyrene also use your **manual memory for that server** when
another member of the same server mentions you in conversation with her. This setting does not
share DM or automatically learned memories with the member who mentioned you. The AI provider
may process these memories when replying to you, as described in section 4.
Old manual memories without an identifiable
server origin are preserved in the profile but isolated from retrieval: they are not automatically
assigned to any guild or DM. You may write new memory in the desired scope; deleting the profile
also removes the old text.

### Learned memories (optional feature)

When the operator enables conversations through **Sign in with ChatGPT**, the bot may learn useful
preferences or personal facts you provide in your own Cyrene conversations. These are separate
records: content, fact key, Discord owner ID, scope, source message/channel IDs and timestamps.
When the feature is enabled, learning defaults to on; no initial manual activation is required.
There are up to 20 retrievable entries per scope, with up to 400 characters each.
They never overwrite your manually authored `/memoria` text. Server memories are used only for
you in that server; DM memories stay separate. Manual memory also follows the scope described above.
Do not send secrets; filters cannot guarantee detection of every sensitive detail.

Use `/memoria` to open the current scope's screen: it displays your manual memory, a selector with
your learned memories pre-selected (unchecking deletes an entry; unchecking all clears the scope),
an optional correction field (`key: new text`), and a checkbox to enable or disable automatic
learning. Inspection is private. Clearing affects the current scope; disabling stops
new automatic writes across all scopes, including pending proposals, without deleting existing entries.
Existing memories remain in context and available for viewing, correction and deletion; uncheck an entry
in `/memoria` to remove it from context. Changes
invalidate pending proposals. `/delete-my-data` removes entries, receipts and learning preferences, subject to section 5.
Entries stop being retrieved after 30 days without updates; the code schedules removal at the
next daily pruning run, subject to failure or downtime. Routine backups exclude entries
and receipts but can include the learning preference in the profile. See section 6 for full copies.

To prevent old messages from recreating deleted facts, we also retain receipts without message text:
your ID, scope, Discord event ID, internal attempt/authorization identifiers and timestamp. Receipts
are scheduled for daily pruning after 30 days, excluded from routine backups and removed with your profile. Events predating
process startup or profile creation, or older than 24 hours, cannot create memories even after receipts
are deleted. Resuming a partial event does not authorize new effects; a new message may propose new
facts. Learning can occur in chat or game questions but uses only your original message, not images,
tools or third-party speech. Ambiguous content may not be saved; filters and AI are not infallible
semantic guarantees.

## 2. Collection limits

- **Images used by vision:** bytes are processed in memory without being written to the bot's
  database by this feature. The image may come from your attachment or the message you reply to
  and may be sent to the selected provider. Its extracted description can form context and a stored
  exchange. Art uploaded to illustrate a `/guia` guide is stored as guide material.
- **Your status, your current game, your presence.** The bot does not even receive that from
  Discord.
- **Passwords, email, phone number, payment details, your HoYoverse account.** None of it is requested to use the bot. If you write those details in a message or memory,
  they may be processed and stored depending on the feature; do not send them. Your in-game UID is a public profile number, not a login.
- **Anything about you in other people's DMs.** The bot only sees its own DMs.

Ordinary bot diagnostics are not designed to store full questions, sources or answers. Team-query diagnostics may include
character IDs and queried-field states. The verifier may log up to three validated issues of up to
240 characters per review, with known account identifiers and game UIDs replaced. These diagnostics
do not include known owner identifiers or game UIDs.

Other operational logs can include server names and IDs and channel names.
The deployed code includes an INFO-level log statement for confirmed deletion requests.
It can record your Discord user ID and the number of rows affected. This finding comes from
reviewing the code. We found no matching entry in the two bot log files examined on
December 23, 2026. The command does not erase operational logs.
To request a review of these records, email pompomnius@gmail.com.

**Servers configured for testing.** The operator runs automated tests in their private server.
On December 23, 2026, new production traces were disabled. This setting does not prevent
the test command from sending reports.
When tracing is enabled, mentions and replies from people
in these servers can also be recorded outside automated tests. To check answers and delivery,
the operator may record exact questions and answers, server, channel, author and message IDs,
timestamps, models, tool arguments and results. The test command can send reports, message links,
results and failure traces to the bot’s private GitHub repository by default. Channel access depends
on the permissions set by each server.

## 3. How long it is kept

- **Test traces.** By default, on the first write of the day, the bot attempts to remove daily
  files dated more than 14 days earlier. Without new writes or if cleanup fails, files may
  remain longer. Reports and results repository history have no confirmed automatic expiry.
- **Game announcements.** There is no fixed expiry. The bot updates or removes a publication
  when it receives the corresponding Discord edit or deletion event.

- **Guide images.** The bot can store uploaded artwork in the database and cache both artwork
  and rendered guides in files on the server. Daily cleanup attempts to remove artwork from the
  database and disk if no guide updated within the last 30 days references it. We have no confirmed
  automatic expiry for rendered images or operational logs.
- **Stored conversations, answer caches, opt-in history index, pending actions and learned memories:** the code schedules daily pruning of
  records older than 30 days. Exchanges, indexed history and pending actions use creation time; learned memories, their last update;
  closed sessions, their closing time (or start time if absent). An active session row is excluded
  from this pruning. Records crossing the limit between runs await the next run; failure or downtime
  can delay deletion. This is not an exact 30-day maximum. Learned-memory retrieval stops using
  entries that have not been updated for more than 30 days. Disabling indexed search or removing the bot purges the index immediately.
- **Server automations (scheduled notices, giveaways, event signups, temporary roles, temporary actions,
  role panels and custom server scripts):** sent/cancelled/failed notices, ended/cancelled giveaways and signups,
  resolved temporary roles or actions, finished/cancelled/failed script runs (`script_execucao`), and script execution logs (`script_log`) are pruned daily 30 days after completion, resolution, or creation, and are excluded from routine backups. Script definitions (`script_servidor`), persistent script state (`script_estado`, honoring any expiry), active items, and role
  panels stay until completed or removed; removing Cyrene from a server purges all automation and script rows
  for that server. Under `/apagar-meus-dados`, personal scripts (`escopo = 'pessoal'`) are deleted, while server-scoped scripts (`escopo = 'servidor'`) have the creator ID anonymized and are automatically paused unless an administrator adopted ownership. Optional AI steps in scripts (`ai_decide` and `ai_transform`) may send fetched messages to the configured AI provider, as described in section 4.
- **Profile, UID, manual memory, build scores and history, and learning preferences:** excluded
  from daily 30-day pruning. The deletion command removes profile-linked data as described in
  section 5.
- **Endgame read from HoYoLAB:** kept while the UID is linked with `/uid` and the season has not
  ended more than 60 days ago; in any case, no record outlives 120 days since its last lookup.
  Changing the UID deletes the old one's records within 15 minutes while the bot is running (unless
  someone else has the same UID linked); `/apagar-meus-dados` deletes them immediately.
- **Summary and Universes read from HoYoLAB:** only the latest reading per UID. It is deleted when
  the UID is no longer linked (within 15 minutes while the bot is running, unless someone else has
  the same UID), after 30 days without a new reading, when HoYoLAB answers that the chronicle is
  private, or immediately by `/apagar-meus-dados`. The list of UIDs Cyrene's account looked up each
  day, with no link to who asked, is kept for at most 2 days.
- **Moderation warnings, moderation and Cyrene action logs (`registro_acao_servidor`), and AI access restrictions (`/ai-access`):** warnings and action/moderation logs do not expire automatically, and active AI access restrictions remain until a timeout expires, staff restores access, or the bot leaves the server. They are server moderation and audit records, include personal data, and are not deleted by `/delete-my-data`; use Contact for requests about these records. Cyrene's **coexistence alert records** (`acesso_ia_alerta`) are pruned daily after 30 days, excluded from routine backups, and deleted by `/delete-my-data`.
- **Published guides and tier lists:** the content stays up for the community, but loses its link to
  you when you erase your data. Unpublished draft records are deleted. Image retention is described above.
- **Dashboard sessions and tokens:** only in memory; 30 minutes of inactivity, at most eight hours
  after login, logout or backend restart end the session.
- **Website UID showcase lookups (`GET /api/hsr/uid/{uid}`):** only in memory, with zero database,
  file or backup persistence — up to 5 minutes for found showcases and up to 60 seconds for
  not-found UIDs, discarded on expiration or backend restart. Imported builds and simulations live
  only in your browser's `localStorage` until you clear them.
- **Audits:** the code provides 90-day retention for local changes and 365 days for global AI
  policies. These records include the changing administrator's ID.
- **AI allowance:** confirmed or released technical receipts are pruned after 90 days; reservations
  with uncertain delivery remain until reconciliation. Closed monthly aggregates may be pruned
  after 13 months when no reservations or dependent receipts remain. Global policy persists even
  if the bot is removed and added again. Pruning depends on backend execution and may be delayed
  by failure or downtime. Usage before this accounting is deployed is not reconstructed.

## 4. Who it is shared with

**No one, for commercial purposes. Nothing is sold, rented or used for advertising.**

What leaves the bot's infrastructure, and only as needed:

- **Discord** — because that is where the bot lives.
- **GitHub** hosts the bot’s private test reports. These can include questions, answers,
  message links and identifiers for debugging. Removing a local copy leaves the repository
  and its history intact.
- **Enka.Network and Mihomo** (public HSR showcase services) — they receive **the in-game UID** when
  you run `/build` or `/perfil` (and other showcase evaluation commands), or when you look up a
  showcase through the website simulator (`GET /api/hsr/uid/{uid}`). Nothing about your Discord
  account goes with it.
- **HoYoLAB** (HoYoverse) — the bot looks up **the in-game UID** in the HoYoLAB battle chronicle,
  using an account owned by Cyrene, not yours, at two moments: when your `/perfil` or `/endgame` is
  opened (by you or by someone who asked for yours, page buttons included) and in an automatic sweep that
  goes through **every UID linked with `/uid`**, one at a time, usually once every 3 days or more
  per UID.
  It only works if you made your battle chronicle public in the HoYoLAB settings. What was read
  (Memory of Chaos, Pure Fiction, Apocalyptic Shadow and Anomaly Arbitration stars, and the teams of
  each side) stays in the bot's memory for up to 6 hours. On `/perfil` the bot also reads the
  chronicle summary (active days, chests opened and the Anomaly Arbitration rank badge) and, when
  someone opens the Universes page, your progress in the Universe modes; this stays in memory for up
  to 24 hours, and the latest complete reading per UID is written to the database (sections 1 and 3).
  If HoYoLAB cannot be queried (daily limit, captcha, outage), the card shows that stored reading
  with its date. A private chronicle does not use the stored reading and also deletes it. `/endgame` shows in a card, **in the
  channel where it was asked and to whoever is in it**, the last floor you cleared in each mode (and
  the Knights and the King of Anomaly Arbitration): the teams with characters and eidolons, the
  stars, the cycles or points and the buff, along with your server nickname and your UID. Any member
  can ask for the `/endgame` of someone with a linked UID, as already happens with `/perfil`. **For the current cycle, the bot writes to the database**, per UID
  and per side played, the team used (characters and eidolons), the cycles or points, the stars and
  the chosen buff, plus the date of the last lookup of your UID and its outcome (read, private,
  unavailable or unsupported server). This is used to compute average cycles and points and the
  teams used, **across every Discord server Cyrene is in**, which she shows when someone asks about
  endgame in any of them or in a DM with her. A side, team or breakdown only shows up with 3 or more players (and with
  0 or 3 or more outside it), and never with your name or UID. This reduces, but **does not
  guarantee**, that no one can work out your result: the averages change when a new UID is read, and
  someone comparing answers before and after could get close to it. The source data is the same
  anyone sees in your public HoYoLAB chronicle. Making the chronicle private makes the bot stop
  receiving new data (it still tries to look the UID up from time to time and gets "private"), but
  does not delete what was already stored. Changing your `/uid` deletes the old UID's records within
  15 minutes while the bot is running, unless someone else has the same UID linked.
  `/apagar-meus-dados` deletes them immediately; a lookup in progress at that moment is discarded
  within 15 minutes, and if someone else keeps the same UID linked, it will be read again.
  The card posted on Discord, with the stars drawn on it and described in the image's alt text, stays
  there like any message. So that no one burns the daily limit of Cyrene's account alone, the bot also
  notes in memory, until the day turns over (UTC), which UIDs each member caused to be looked up (at
  most three new ones a day); this is not written to the database. The list of UIDs Cyrene's account
  looked up that day, without saying who asked, is written to the database for up to 2 days, so a
  bot restart does not reset that count. The bot never asks for your account login, password or
  cookies.
- **Search engines** — when the bot cannot answer a game question from what it already has, a search
  about **the subject of the question** is sent, through a self-hosted metasearch instance, to
  public search engines. The subject is sent, not your identity.
- **Game data services** (event calendar, character images) — they receive only the request for the
  data; none of yours.

**AI processing may be local or use external providers, depending on the instance configuration.**
The operator reports switching providers during testing and operation and frequently evaluating
the bot with ChatGPT/Luna. Cyrene may send messages and necessary context to different providers
to generate answers and evaluate the bot's operation during model tests. Testing these answers
differs from a provider using the content to train or improve its models.

The code supports local processing (Ollama and llama.cpp) and optional external providers
(ChatGPT subscription via Sign in with ChatGPT, the OpenAI API via API key, Google's Gemini API
via Google AI Studio API key, and Anthropic's Claude API),
depending on the instance configuration. The OpenAI and Google API key integrations for answer generation
are separate from the ChatGPT subscription. Generation requests through the Responses and Gemini
Interactions APIs send `store: false`. These integrations do not enable automatic memory learning.
Gemini Decisions requests for spontaneous
participation and reactions are separate from answer generation and do not send the `store: false`
option. We cannot guarantee zero retention or logging by the provider. There is no separate
external router through Vercel AI Gateway.

If an external generation provider is enabled by the operator, it may
receive the question, history and context needed to answer, including third-party excerpts from
section 1 and the author's memories; the
vision slot may also send an image addressed to the bot. Do not send secrets or sensitive
information to the bot. Contact the operator to learn which configuration is active.

With **Sign in with ChatGPT**, OpenAI may receive Cyrene instructions, conversation context
(including third-party excerpts described in section 1), the author's manual and learned memories,
necessary tool results and attached images when vision is enabled.
The operator's ChatGPT account
only authorizes subscription use; personal conversations, saved memories, account profile and
other agents' sessions are not imported. `store: false` does not guarantee absence of provider
retention or logs. Activation requires an operator decision and community notice, not merely deployment.

No automatic collection for training was found in the examined message flow. Local training tools
require separately supplied data and explicit confirmation from their operator; this does not establish
which data has been used outside that flow. This policy makes no guarantee about third-party training
or retention. Processing, retention periods and
data locations at external services depend on those providers' terms; the local 30-day rule and
deletion command are not a guarantee about third-party copies. For information or requests
concerning this processing, use [Contact](#contact).

### OpenAI: model improvement and retention

According to official documentation, eligible personal ChatGPT/Codex content may be used for
improvement depending on account controls. ChatGPT training controls apply to Codex. This does
not establish training on specific Cyrene messages.
([Codex with a ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan))

The operator reported using a **personal ChatGPT Plus account**, that **Improve the model for
everyone** had been on, and that it was turned off, confirmed on **October 6, 2026, at 19:09 UTC**.
Under the official rules, after opting out, new ChatGPT conversations and Codex tasks are not used
for training, subject to the voluntary-feedback exception below. This confirmation does not establish
whether earlier content was used, delete history or undo any earlier use.
**Include environments** separately controls additional context and still needs confirmation.
This account's opt-out does not automatically extend to other providers or accounts used in the future;
each configuration requires its own assessment.
([Data controls](https://help.openai.com/en/articles/7730893-data-controls-in-chatgpt))

Business, Enterprise, Edu and API inputs/outputs are not used for model improvement by default,
under their own rules. Voluntary feedback submitted to OpenAI may allow use of its associated
conversation even after opting out.
([Data use for improvement](https://help.openai.com/en/articles/5722486-how-your-data-is-used-to-improve-model-performance))

**No training does not mean zero retention.** Retention depends on the service, configuration and
applicable policies. API retention periods and Temporary Chat rules are not attributed to the bot's
OAuth access without confirming their applicability.
([ChatGPT retention](https://help.openai.com/en/articles/8983778-chat-and-file-retention-in-chatgpt),
[API data controls](https://developers.openai.com/api/docs/guides/your-data))

We have yet to confirm all terms applicable to the bot’s OAuth access and additional controls, including **Include environments**, where applicable. Disclosing possible
training does not grant permission to use Discord content
or declare compliance with Discord or provider policies.

## 5. Your rights

Under Brazil's LGPD (Law 13.709/2018) you may request access, correction, deletion, or information
about how your data is used. In practice, without asking anyone:

| What you want | Command |
|---|---|
| See or change what the bot remembers about you | `/memoria` |
| Change or remove your in-game UID | `/uid` |
| Delete profile-linked data, subject to the exceptions below | `/delete-my-data` (Portuguese `/apagar-meus-dados`) and confirmation in the form |

`/apagar-meus-dados` opens a form with a preview and a confirmation checkbox. Leaving it unchecked
deletes nothing. Confirming performs irreversible deletion of your profile, stored name, UID, manual
and learned memory, learning preferences and receipts, linked sessions and exchanges,
your messages in any opt-in server history index, pending actions you requested, your server
automation records and participations (scheduled notices, giveaways, role panels, event signups,
temporary roles and temporary actions), Cyrene coexistence alert records, build scores
and history, the endgame, summary and Universes read from HoYoLAB for your UID (including that of
anyone sharing the same UID) and your drafts. Published guides and tier lists are anonymized; moderation
warnings, moderation and Cyrene action logs (`registro_acao_servidor`), and active AI access restrictions remain. The command does not clear guide image caches or other caches without a direct profile link. See section 3 for retention. The command does not delete Discord messages, third-party
copies, existing backups, game announcements, operational logs, test traces or reports. Use [Contact](#contact)
to request a review of those records. It also does not reset server usage or remove its technical receipts
or administrative action audits; those follow section 3 retention. Use Contact for requests about
these records.

For any other request — including a copy of your data — use [Contact](#contact). Answered within
7 days.

Uncheck the automatic learning box in `/memoria` to stop new learned-memory
writes, and uncheck entries you do not want in context. Not mentioning the bot does not
prevent your text from being read in excerpts requested by others. Server administrators can disable
AI with `/ia`, block channels with `/permissoes`, and turn off each action per channel in the
dashboard. Use Contact for other requests or objections
to processing your data.

## 6. Security and where the data lives

The database runs on a private server in Germany with authenticated administrative access.
On December 23, 2026, we verified that PostgreSQL, server swap, new automated backups,
and the current bot log use a LUKS2-encrypted volume. The bot is configured to write new test
diagnostics and guide caches to that same volume. Before the migration, some backups, logs,
test files and caches were stored outside that volume. We cannot confirm encryption at rest for every historical file, system log or
copy held by a third party.

**Routine backups** support service recovery. They exclude the contents of conversation
sessions and exchanges, answer caches and paged answers, learned memories and their receipts,
scoped manual memories, the lore and optional server history indexes, pending confirmations,
scheduled notices, giveaways and entries, event signups and participants, temporary roles and
temporary actions. They may include Discord IDs, profiles and older profile memories, scores,
guides, tier lists, warnings, moderation and Cyrene action logs (`registro_acao_servidor`), game announcements, settings, counters, allowance receipts,
audit records and role panels.

Rotation targets up to 14 routine files on the server and seven on the operator’s Mac.
These are file counts, not deletion deadlines. The server checks the dates in filenames
against modification order. Inconsistent dates can stop rotation and leave extra files.
We verified FileVault and encryption of the volume holding the Mac copies we checked.
A scheduled transfer can fail.

**Recovery archives** are separate. A full database snapshot can include the records
excluded above. We also preserved older backups, logs, test traces, reports and cached
images in encrypted storage for migration recovery. The bot’s deletion command does not
rewrite these archives or existing backups. They may retain previously deleted data for
more than 30 days. There is no confirmed automatic expiry for the migration archives.
Email pompomnius@gmail.com to request review or deletion.

Test traces and reports are stored separately from the database. The dashboard keeps
Discord OAuth sessions and tokens in memory.

No system is perfect and absolute security cannot be promised. Context features may process data
about people who did not invoke the bot, as described in section 1.
Global-role limits are imposed by the application; whoever controls the infrastructure or
administrative database credentials remains technically able to access data and change the
system. The dashboard provides no shortcut for that access.

## 7. Children

Discord requires users to be 13, or older depending on the country. This bot follows the same rule
and is not directed at children. If you know of a child's data stored here, tell the developer
through [Contact](#contact) and it will be deleted.

## 8. Changes to this policy

Changes are recorded in this repository's history, with dates. If one of them materially changes
what is stored, for how long or which providers receive it, it will be announced in the support server before taking effect.

## Contact

- Support server: https://discord.gg/pompom
- Email: pompomnius@gmail.com
