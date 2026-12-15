---
title: Cargos e comandos
nav_order: 4
---

# Cargos e comandos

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

O ping de cada jogador também aparece na lista de jogadores (tecla **Tab**).

## Comandos da equipa

| Comando | Quem | O que faz |
|---|---|---|
| `/silenciar <jogador> <minutos> [motivo]` | helper, admin, dono | silencia |
| `/dessilenciar <jogador>` | helper, admin, dono | tira o silêncio |
| `/cargo dar <jogador> helper\|builder\|admin\|dono` | admin (helper e builder), dono | dá um cargo |
| `/cargo tirar <jogador>` | admin, dono | tira o cargo |
| `/cargo lista` | admin, dono | mostra quem tem cargo |
