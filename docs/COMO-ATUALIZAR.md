# Como atualizar a wiki

A wiki é esta pasta `docs/`: cada página é um ficheiro `.md` e o GitHub Pages publica-a sozinho quando muda no `main`.
Para ver o site: **Settings → Pages → Deploy from a branch → `main` / `docs`** (uma vez só). Fica em
`https://marmegarei.github.io/bluestarbirth-releases/`.

## Quando entra uma coisa nova

1. **Changelog** (`changelog.md`): uma linha no topo, no dia certo, em linguagem de jogador (o que muda para quem
   joga, não como foi feito).
2. **Página do assunto**: acrescentar à página que já existe (ex.: um minério novo vai para `minerios.md`) ou criar
   uma página nova com o cabeçalho:
   ```yaml
   ---
   title: Nome no menu
   nav_order: 5
   ---
   ```
3. **Em breve** (`em-breve.md`): tirar dali o que entrou.
4. Imagens em `assets/img/`: os ícones ampliados 4× sem suavizar (16×16 → 64×64, `.png`), as capturas em `.webp` com até 1600 px de
   largura e sem nomes de jogadores.

## Versão ainda por sair

Enquanto uma versão está a ser preparada, as partes por fazer ficam em comentários `<!-- POR COMPLETAR: ... -->`
(não aparecem no site). Para as encontrar: `grep -rn "POR COMPLETAR" docs/`. No lançamento, trocar "(por sair)" pela
data e apagar os comentários que sobrarem.

## Regras

- pt-PT, frases curtas, "tu".
- Só o que já está no servidor real; o resto vai para `em-breve.md`.
- Nada de endereços, IPs, nomes de pastas pessoais ou pormenores de código: este repositório é público.
