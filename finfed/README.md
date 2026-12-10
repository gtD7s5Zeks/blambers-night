# finfed

- **Status:** ideia
- **Responsáveis:** maltarolo (autor da ideia)
- **Participantes:** adriano
- **Atualizado em:** 2026-12-09

Uma camada **federada de microtransações via Pix** (R$ 0,01 a R$ 0,99), com contabilidade
distribuída e anonimato para quem usa. Serviria para duas coisas: barrar bots em comunidades
(acesso só para quem tem conta bancária) e financiar coletivamente projetos independentes.

_Resumo feito com IA a partir das conversas do Fórum IA (XMPP) de 2026-12-06 e 2026-12-07 e de
dois vídeos de demonstração do maltarolo, revisado por adriano. Ideias do maltarolo; falta a
concordância dele com este registro._

## De onde veio: a prova de conceito do captcha de Pix

O maltarolo montou um "Portal Seguro Anti-Bot" (vídeo de tela, 2026-12-05) em duas camadas:

1. **Prova de humanidade, sem pagar.** A página gera uma cobrança Pix real de alguns centavos. A
   pessoa lê o QR Code no app do banco, **não paga**, só vê o valor e clica no botão certo entre
   uns dez valores parecidos. Isso prova que ela tem um app bancário, e um bot em geral não tem.
2. **Micropagamento com estorno.** A pessoa paga os centavos, o valor é estornado e ela recebe
   uma chave de acesso de longo prazo. Na demo, o pagamento é simulado por um webhook falso do
   banco.

Quem passa entra numa "área VIP" com o conteúdo restrito.

### Limites que ele mesmo aponta

- O captcha (camada 1) é um teste fraco, mas filtra muitos bots.
- O depósito com estorno instantâneo (camada 2) é impraticável: o Bacen marcaria a conta.
- Vender isso como captcha para terceiros atrairia assédio judicial, bloqueios pelo excesso de
  demanda e talvez aumento de tarifa. Só uma empresa grande aguentaria, e mesmo assim sairia mais
  caro que um Cloudflare, por depender de dados bancários únicos.
- Como produto simples, já serve: uma empresa de "livepix" ou alguém que abra uma conta virtual e
  venda "acesso" pode usar hoje. É leve.

## A ideia de verdade: algo federado

- **Microtransações de R$ 0,01 a R$ 0,99.** São valores irrisórios, o que permite **federar a
  contabilidade**. Segundo ele, isso protege a ferramenta de lobby e protege as bandeiras de mau
  uso no sistema bancário.
- **Anonimato para quem usa,** deixando a responsabilidade pelos dados com o Bacen e a Receita
  Federal. Ele baixou a documentação do Bacen para ver o que é viável e diz já ter ideias.
- **Financiamento coletivo federado:** "aparelhar e unificar uma classe federada, um
  financiamento coletivo".
- **Comunidades sem robô:** um blog ou serviço com acesso restrito pelo captcha de Pix, dentro de
  uma bolha federada (o exemplo foi o isacloud), com a "comunidade crescendo sem robô".
- **Hospedagem própria:** usar XMPP ou outro protocolo federado para encaminhar o acesso a uma
  máquina pessoal por IPv6, sem alugar servidor.

## Motivação: distribuir projetos independentes

O maltarolo está terminando o **AMK**, um buscador e editor de trechos de mídia (demo em vídeo,
2026-12-07):

- transcreve áudio e vídeo com modelos locais e indexa o texto;
- busca uma palavra em todas as mídias e mostra o trecho, o timestamp e o vídeo no ponto exato;
- monta uma timeline com trechos de mídias diferentes e exporta para editor (EDL, XML, OTIO) ou
  renderiza (mp3, wav, h264, prores, vp9);
- classifica cada trecho por tema e compara a confiança de vários classificadores;
- tem uma "entrada universal de metadados" no formato (evento, timestamp): qualquer ferramenta
  que diga saber o que há numa mídia pode ser fonte, e o usuário define quanto confia nela.

Ele diz que já atingiu os objetivos de produção, mas não vê uma forma orgânica de oferecer o app
e o serviço, e que o GitHub não gera comunidade em volta de uma ideia. O finfed seria o modelo de
distribuição e sustento para ferramentas assim.

## Referência discutida

- **ns-protocol** (<https://github.com/nome-social/ns-protocol>), whitepaper de 2024 com uma
  proposta parecida. Pontos levantados no fórum:
  - não há código, só o PDF; a licença MIT não combina com o modelo freemium descrito;
  - o maltarolo foi ao evento para o qual o projeto dizia ter sido feito e não achou sinal dele;
  - o modelo dele "está longe do que eu vislumbrei";
  - "nome social" é um nome ruim para uma especificação, porque conflita com o direito ao nome
    social das pessoas trans (apontado pela Isadora).

## Discussões

- [discussoes-2026-12-09.md](discussoes-2026-12-09.md): crescimento federado, posse de
  identidade, fricções do XMPP, compliance e Pix (grupo eff@canais.voz.social.br).

## Perguntas em aberto

- O que as regras do Pix e do Bacen permitem: cobranças sem pagamento em massa, estornos,
  microtransações frequentes?
- Como federar a contabilidade: quem guarda o quê, e como as instâncias se reconciliam?
- Como dar anonimato sem esconder do Bacen e da Receita o que a lei exige?
- O captcha de Pix como porta de entrada de comunidades: quem emite a cobrança, e com qual conta?
- Por onde começar o financiamento coletivo federado?
