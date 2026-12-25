---
title: Cargos, crachás e comandos
nav_order: 14
---

# Cargos, crachás e comandos

## Cargos

Alguns jogadores têm um cargo, que aparece antes do nome no chat e na lista de jogadores (por exemplo `[Admin]`).

| Cargo | O que pode |
|---|---|
| `[Helper]` | expulsar e silenciar jogadores sem cargo |
| `[Builder]` | mudar o **seu** modo de jogo e teletransportar-se, para construir; não mexe nos outros |
| `[Admin]` | quase tudo; dá e tira os cargos de helper e builder |
| `[Dono]` | tudo |

- Ninguém expulsa, bane, silencia ou muda o cargo de quem tem um cargo **igual ou superior**.
- O cargo de dono só se dá na consola do servidor.

## Crachás

Os crachás aparecem a seguir ao cargo, ao lado do nome, no chat e no Tab (até 3). **Nenhum crachá se compra.**

| Crachá | Como se ganha |
|---|---|
| ♛ **Matador do Dragão** (lendário) | derrotar o Ender Dragon |
| ☠ **Matador do Wither** (épico) | derrotar o Wither |
| ◉ **Caçador do Guardião Ancião** (raro) | derrotar um Elder Guardian |
| ⚑ **Herói da Vila** (épico) | chegar ao Herói da Vila V |
| ✦ **Mão na Massa** (comum) | recolher as missões semanais todas em 4 semanas |
| ✧ **Incansável** (raro) | o mesmo em 12 semanas |
| ✪ **Um Ano de Missões** (lendário) | o mesmo em 52 semanas |
| ⚐ **Viajante** (comum) | carimbar 10 lugares no [Livro dos Lugares](lugares.md) |
| ⚑ **Cartógrafo** (raro) | carimbar 50 lugares |
| ✵ **Volta ao Mundo** (lendário) | carimbar todos os lugares |
| ⚒ **Aprendiz de Arqueólogo** (comum) | desenterrar 25 vestígios ([arqueologia](arqueologia.md)) |
| ⚱ **Arqueólogo** (raro) | desenterrar 150 vestígios |
| ⚑ **Mão na Terra** (raro) | ajudar a acabar uma [escavação grande](arqueologia.md#a-escavação-grande) |
| ⚰ **Sono Leve** (épico) | abrir a arca de um [túmulo](arqueologia.md#os-túmulos) |
| ☥ **Mestre das Coleções** (lendário) | achar as trinta peças das seis coleções |
| ✦ **Fundador** (lendário) | dado pela equipa: esteve cá desde o início |
| ⚒ **Testador** (raro) | dado pela equipa: ajudou a testar o servidor |
| ❤ **Ajudante** (raro) | dado pela equipa: ajudou outros sem pedir nada em troca |
| ▲ **Construtor** (épico) | dado pela equipa: uma construção que ficou na memória |
| ☀ **Participante de evento** (comum) | dado pela equipa num evento |

Vês os que tens e os que te faltam no separador dos **Crachás**, ao lado do inventário, ou com `/cracha`.

Os dos bosses contam para quem deu o golpe final, ou para o último jogador que lhe bateu. Um crachá novo aparece logo
ao lado do nome, se houver lugar.

## Silenciar

Um helper, admin ou dono pode silenciar-te por um tempo (até 7 dias), com um motivo. Enquanto estás silenciado não
consegues escrever no chat nem usar `/msg`, `/me`, `/teammsg` ou `/say`. O jogo diz-te quantos minutos faltam e avisa
quando já podes falar.

## Comandos para todos

| Comando | O que faz |
|---|---|
| `/guia` e `/regras` | o guia e as regras do servidor |
| `/hub` ou `/spawn` | volta à [ilha de chegada](hub.md) |
| `/mundos` | o menu dos [três mundos](mundo.md) |
| `/reino` | o [teu reino](reino.md#comandos) |
| `/amigos` e `/perfil [jogador]` | os [amigos](amigos.md#comandos) |
| `/estacao` | em que [estação do ano](estacoes.md) estamos |
| `/lugares` | o [Livro dos Lugares](lugares.md) |
| `/banca` | como vai a [banca da estação](hub.md#a-banca-da-estação) |
| `/ruinas nao` e `/ruinas sim` | se a tua casa pode ficar [em ruínas](arqueologia.md#as-casas-da-edição-passada) quando o mundo renasce |
| `/confortos` | liga e desliga os [pequenos confortos](confortos.md) |
| `/estatua` | as tuas [estátuas](lembrancas.md#estátuas) |
| `/luzes visitas` | as luzes que se acendem [quando chega uma visita](reino.md#receber-visitas) |
| `/pesca` | liga ou desliga a [pesca com luta](quinta.md#pesca-com-luta) |
| `/ping` | mostra o teu ping em milissegundos |
| `/ping <jogador>` | mostra o ping de outro jogador |
| `/bsb acoes` | lista as teclas de ação do servidor (quando houver) |
| `/diario` | o [diário de coleções](diario.md) |
| `/missoes` | as [missões](diario.md#missões) diárias e semanais |
| `/duststar` | quanto [Duststar](diario.md#duststar) tens |
| `/loja` | a [loja](loja.md) de cosméticos |
| `/guarda-roupa` ou `/gestos` | o que vestes e os gestos da tua roda |
| `/gesto <1 a 6>` | faz o [gesto](loja.md#gestos) desse lugar da roda |
| `/cracha` | o menu dos crachás |
| `/cracha lista` | os teus crachás |
| `/cracha mostrar <crachá>` | mostra ou esconde esse crachá ao lado do nome |
| `/report` | manda à equipa uma sugestão, um bug ou uma queixa ([em baixo](#reports)) |

O ping de cada jogador também aparece na lista de jogadores (tecla **Tab**).

## Comandos da equipa

| Comando | Quem | O que faz |
|---|---|---|
| `/silenciar <jogador> <minutos> [motivo]` | helper, admin, dono | silencia |
| `/dessilenciar <jogador>` | helper, admin, dono | tira o silêncio |
| `/cargo dar <jogador> helper\|builder\|admin\|dono` | admin (helper e builder), dono | dá um cargo |
| `/cargo tirar <jogador>` | admin, dono | tira o cargo |
| `/cargo lista` | admin, dono | mostra quem tem cargo |
| `/cracha dar\|tirar <jogador> <crachá>` | admin, dono | dá ou tira um crachá |
| `/moderar` | admin, dono | menu da equipa (em baixo) |
| `/tickets` | admin, dono | os [reports](#reports) dos jogadores: ver, ir ao sítio, fechar e reabrir |
| `/cambista` e `/cambista remover` | operador | põe ou tira o [Cambista](minerios.md#bluedust) |

## Reports

<img src="assets/img/report-menu.webp" alt="O menu do /report, com um botão para cada tipo: Sugestão, Bug, Jogador e Batota / hacks" loading="lazy">

Para mandares à equipa uma **sugestão**, um **bug**, ou uma queixa de um **jogador** (insultos, roubos, destruir
construções) ou de **batota** (voar, ver através de blocos, duplicar itens):

- Escreve `/report`, carrega no botão do tipo (e escolhe o jogador, se for sobre alguém) e depois escreve no chat o que se passa.
  Essa mensagem só vai para a equipa. Escreve `cancelar` para desistir; ao fim de 3 minutos o chat volta ao normal.
- Ou de uma vez: `/report sugestao <texto>`, `/report bug <texto>`, `/report jogador <nome> <texto>` ou
  `/report batota <nome> <texto>`.
- O report guarda o sítio onde estás e para onde olhas, por isso faz o report de um bug ao pé dele.
- Quando a equipa o resolver, recebes um aviso (logo, ou quando voltares a entrar).
- De 3 a 256 letras, um report por minuto e no máximo 5 por resolver de cada vez. Também podes reportar se estiveres
  silenciado ou congelado.

A equipa vê tudo num menu (`/tickets`), com filtros por tipo e por jogador, e pode ir ao sítio do report.

## O que a equipa pode fazer

Para apanhar batota e quem duplica itens, os admins têm um menu (`/moderar`) com a lista dos jogadores. Podem:

- ir ter contigo ou trazer-te até eles;
- ver o teu inventário, armadura e baú do Ender;
- **congelar-te** (ficas parado, mas podes falar no chat) para conversarem contigo;
- silenciar, expulsar ou **banir** por um tempo (de 1 hora a 30 dias, ou para sempre), com o motivo;
- ficar **invisíveis** para ver o que se passa.

Tudo o que fazem fica registado no servidor, com o nome de quem o fez.
