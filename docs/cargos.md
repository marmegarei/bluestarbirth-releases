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

## O que a equipa pode fazer

Para apanhar batota e quem duplica itens, os admins têm um menu (`/moderar`) com a lista dos jogadores. Podem:

- ir ter contigo ou trazer-te até eles;
- ver o teu inventário, armadura e Ender Chest;
- **congelar-te** (ficas parado, mas podes falar no chat) para conversarem contigo;
- silenciar, expulsar ou **banir** por um tempo (de 1 hora a 30 dias, ou para sempre), com o motivo;
- ficar **invisíveis** para ver o que se passa.

Tudo o que fazem fica registado no servidor, com o nome de quem o fez.
