# Discussões de 2026-12-09 — crescimento federado, posse e compliance

Registro das discussões do grupo eff@canais.voz.social.br (XMPP) do dia 2026-12-09, sobre temas que
se conectam ao finfed: Pix, sustentabilidade do XMPP brasileiro, posse de identidade e compliance.

_Resumo feito com IA a partir do histórico do chat do dia, revisado por adriano. Participaram da
conversa maltarolo, isafashiondev (Isa) e adriano. Falta a concordância deles com este registro._

## SWOT do ponto de vista do usuário

- A Isa publicou um documento "SWOT do ponto de vista do usuário XMPP, Fediverso e Big Techs"
  (PDF; o repositório só aceita .md/.html, então aqui fica só a menção). O maltarolo leu e
  apontou dois pontos:
  - as comparações sofrem de viés de amostragem: o público atual do XMPP tem perfil e necessidades
    diferentes dos novos grupos que podem chegar;
  - falta definir o que é **crescimento orgânico e sustentável**: quantos usuários ativos
    justificariam quantas instâncias federadas?
- Cálculo feito pela Isa: para atender ~150 milhões de usuários (escala do WhatsApp) seriam
  necessárias ~300 mil instâncias XMPP para a federação e sua resiliência fazerem sentido —
  inviável como meta.

## Monetização e sustentabilidade

- "Ninguém paga por mensagem": não há como monetizar XMPP diretamente (posicionamento da Isa).
- Referência: a Signal Foundation recebe ~US$ 30 milhões/ano em doações porque empresas se
  interessam no que ela constrói.
- Modelo traçado pela Isa: não monetizar dados de pessoas "jamais"; receita via consultoria para
  empresas que queiram mensageria soberana; construção de confiança e relação com a comunidade.
- Maltarolo conecta com o finfed: gerar vínculo e marca para facilitar doação, e usar o **Pix
  (sem retenção)** para dar posse e portabilidade e permitir movimentação financeira no ambiente
  federado; também sugere empresas terceirizadas com selo de parceria como forma de "fabricar
  compliance".

## Posse, identidade e JID descentralizado

- Isa: o problema da "posse" não é só a bigtech, é que nem a operadora menor (isaCloud) é dona do
  círculo — quem deveria definir até quando o círculo existe e em qual servidor é o dono dele.
  O **JID descentralizado** (em fase inicial) daria posse e portabilidade ao menos da identidade.
- Maltarolo: posse de identidade não precisa ser única — um usuário pode ter várias identidades
  como tem vários Pix (mas um só CPF). "Ter posse é mais válido que garantir usuário único."
- Ideia recorrente dos dois: o produto "mensageria" não é o mesmo em cada ambiente
  (dados/publicidade/aderência ao Estado). WhatsApp é infraestrutural, "balcão de serviços"; o
  isaCloud cuida das conversas que realmente importam — analogia com e-mail de trabalho vs.
  pessoal.

## Fricções do XMPP e o trabalho da Isa no isaCloud

- A Isa descreve a luta "meio sozinha" para facilitar o XMPP para o usuário comum:
  - OMEMO é muito friccionado para o usuário final;
  - múltiplos implementadores seguem as regras de forma desigual, e os próprios clientes XMPP
    afastam usuários;
  - bloqueios de loja (aguardando revisão do Google Play; a Apple demora meses).
- Extensões que o isaCloud implementa além do protocolo padrão: agendamento de mensagens, canais
  leves (para mobile sem push), círculos, comunidades, contas supervisionadas, stickers, gifs.
- Correções que a Isa esperava há anos: link de convite para registrar conta (quebrado no
  Conversations), bugs de OMEMO em grupos privados, fluxo de aprovação de contatos e ingresso em
  grupos/canais, arquivamento real de grupos (hoje "arquivar" remove dos contatos).
- Dados citados: o isaCloud sozinho deve representar mais de 50% da comunidade brasileira
  (~700 pessoas); o usuário médio "se lixa" para segurança e criptografia e usa XMPP por onde
  estão os amigos.
- Adriano: conversa privada não é o foco do fediverso; a fortaleza "segurança" vale menos se o
  receptor simplesmente tira print da conversa.

## Comunidade, viés eurocêntrico e LLMs

- A Isa tenta se aproximar da comunidade de desenvolvedores XMPP há dois anos: considera-a
  conservadora, resiste a "tropicalizações" relevantes para o Brasil/América Latina, não aceita
  contribuição com assistência de LLM, e ela não conseguiu espaço na newsletter da XSF.
- Maltarolo: não dá para deixar um viés eurocêntrico delimitar as relações internas do federado;
  sugere até um fork do protocolo como horizonte e expor os feitos do isaCloud aos gerentes
  federados para consolidar práticas na mão e formalizar depois.
- Sobre IA: maltarolo acha que em menos de um ano os resistentes estarão "desesperados por acesso
  à LLM", é lógica de revolução industrial, e que é preciso "aparelhar isso pro sul global";
  lembra que "slop sempre existiu" (relatos de profissionais de mainframe em bancos já nos anos
  2010). A Isa observa que no universo federado todos são contra assistência de IA, de qualquer
  origem.

## Compliance como conquista ativista

- Maltarolo desenvolve a ideia de **compliance** como alvo de ativismo, com exemplos brasileiros:
  - mães de crianças neurodivergentes e o lobby canábico (associações com direitos de produção
    que hoje superam os da indústria farmacêutica);
  - associações de surfe em Santa Catarina que chegando alto no compliance impediram até
    professores de educação física de dar aula de surfe.
- Alerta: mensageria marginal que começar a transmitir vídeo sem mecanismos de controle vai sofrer
  assédio judicial via LGPD; "voar baixo, fora do radar do lucro" é proteção, mas disputar mercado
  (ser cliente do Estado) traz o compliance como problema.
- Proposta (ligada ao finfed): fabricar compliance via validação Pix sem retenção, com empresas
  terceirizadas seguindo padrões mínimos e recebendo selo de parceria, mantendo controle e escolha
  do usuário.

## Experiência e necessidades reais

- Maltarolo: no fundo as pessoas só querem compartilhar algo, debater ou ser percebidas; os apps
  são em parte "jogo social". Vale mapear necessidades simples antes do ferramental.
- Contraponto que ele mesmo levanta: o pai de família pode adore grupo de família e a juventude
  odiar; canais moderados de temas neutros podem florecer (num canal de fotografia, por exemplo,
  EXIF e malware ganham peso).

## Projetos citados

- **dudewhat** (maltarolo): ferramenta para transformar mp3 em playback; containers no Solus com
  problemas de comunicação com o host — prevê usar XMPP para pedidos e entregas.
- **isacloud** (Isa): nuvem XMPP brasileira com as extensões acima; foi citada em conversa no canal
  "usuários gnu".

## Perguntas em aberto (herdadas do README)

- O que define crescimento orgânico e sustentável para o XMPP brasileiro (número de instâncias,
  capacidade de atendimento)?
- Como o Pix (sem retenção) entra na prática: quem valida, quem emite, com qual conta?
- Como o JID descentralizado muda a questão da posse e da portabilidade de identidade?
- Vale expor os feitos do isaCloud aos gerentes federados para virar prática consolidada?