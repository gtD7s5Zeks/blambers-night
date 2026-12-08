# AGENTS.md — blambers-night

Repositório de ideias de um grupo que quer tocar vários projetos juntos. Aqui ficam as ideias, as
discussões e as decisões de cada projeto, não o código. Estas regras valem para pessoas e para
agentes de IA.

## Estrutura

- **Uma pasta por projeto**, na raiz, com nome curto em minúsculas e hífens (`captcha-pix/`,
  `amk/`).
- Cada projeto tem pelo menos um `README.md` que começa com este cabeçalho:

  ```markdown
  # Nome do projeto

  - **Status:** ideia | em discussão | em andamento | pausado | arquivado
  - **Responsáveis:** quem puxa o projeto
  - **Participantes:** quem está colaborando
  - **Atualizado em:** AAAA-MM-DD

  Resumo em até 3 frases: o problema e a proposta.
  ```

- Outros arquivos, se o projeto precisar: `ideias.md` (rascunhos e brainstorm), `decisoes.md`
  (o que foi decidido, quando, por quem e por quê; só se acrescenta, nunca se apaga),
  `referencias.md` (links, papers, projetos parecidos).
- O `README.md` da raiz é o índice: uma linha por projeto, com nome, status e resumo de uma frase.
  Quem cria ou muda o status de um projeto atualiza o índice no mesmo PR.
- Uma ideia que ainda não tem projeto vai para `ideias-soltas.md`, na raiz. Quando ganhar forma,
  vira uma pasta própria.

## Formatos

- **Só `.md` e `.html`.** Nada de PDF, DOCX, planilhas ou binários.
- HTML autocontido: CSS e JS dentro do próprio arquivo, sem scripts, fontes ou rastreadores de
  fora. Precisa abrir offline, direto do disco.
- Mídia grande (vídeo, áudio, imagens pesadas) não entra no repositório: coloque um link e uma
  descrição em texto do que ela mostra. Um link pode morrer; a descrição fica.
- Diagramas em texto (Mermaid dentro do `.md`, ou SVG embutido no `.html`).
- Datas em ISO (`2026-12-07`). Textos em português do Brasil.

## Cooperação

- **Ninguém faz commit direto na `main`.** Toda mudança vai por branch e pull request.
- Um PR mexe em um projeto só. Mudança de regra (este arquivo) é um PR à parte.
- Texto de outra pessoa não se reescreve nem se apaga sem ela concordar: proponha no PR, comente
  ou acrescente embaixo com sua assinatura.
- Discordância se registra, não se apaga: as duas posições ficam no texto até haver uma decisão
  em `decisoes.md`.
- Quem entra num projeto se coloca em **Participantes**. Projeto sem atualização há 3 meses passa
  para `pausado`, e quem quiser pode retomá-lo.
- Quando um projeto virar software, o código vai para um repositório próprio; a pasta daqui
  guarda o link e continua com as decisões.

## Privacidade e segurança

- Nada de tokens, senhas, chaves ou `.env`.
- Nada de dados pessoais de terceiros (e-mail, telefone, CPF, endereço).
- Conversa de chat, grupo ou fórum só entra com a concordância de quem falou. Prefira um resumo
  das ideias a copiar as mensagens.
- Ideia de outra pessoa se credita a ela.

## Uso de IA

- Texto gerado ou resumido por IA é marcado como tal (ex.: "_resumo feito com IA, revisado por
  fulano_"), e alguém do grupo o revisa antes do merge.
- Agentes seguem este arquivo, não inventam fatos, citam as fontes e não mexem em projetos fora
  do pedido.
- Agentes não fazem merge nem push na `main`: abrem PR e deixam a decisão com uma pessoa.
