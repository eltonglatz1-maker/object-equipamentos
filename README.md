# Object Equipamentos — site

Site institucional de **objectequipamentos.com.br**, publicado pelo GitHub Pages a partir da branch `main`.

## Estrutura
- `index.html` — página inicial (contato). Botão **Login** no canto superior direito (`#btn-login`).
- `login/index.html` — ponto de entrada do sistema interno (hoje: aviso "em construção").
- `CNAME` — domínio próprio do GitHub Pages. Não apagar.
- `.nojekyll` — serve os arquivos como estão.

## Fluxo de alterações
1. Pedido no chat → alteração feita localmente em `F:\Jarvis\sites\object-equipamentos`.
2. Versão offline apresentada para aprovação.
3. Aprovado → `git commit` + `git push` na `main` → GitHub Pages publica em 1–2 minutos.

## Ligar o Login ao sistema
Quando o sistema existir, troque o `href="/login/"` do `#btn-login` em `index.html` pelo endereço do sistema
(ou transforme `login/index.html` num redirecionamento).

## DNS (Registro.br)
- `A` @ → 185.199.108.153 / 185.199.109.153 / 185.199.110.153 / 185.199.111.153
- `CNAME` www → `<usuario>.github.io`
- Registros `MX`/e-mail (Titan) mantidos como estavam.
