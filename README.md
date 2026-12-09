# Palavra do Dia

Jogo de adivinhação de palavras de cinco letras, com seis tentativas por dia e login obrigatório via Discord.

**Chave única do projeto:** `E26-2C-DAA8-8F52-D9C3-C33F`

## Como funciona
- **Interface:** HTML5, CSS3 e JavaScript puro. Grade e teclado são criados direto no DOM (`public/app.js`). Animações CSS: `pop` ao digitar, `shake` em erro e `flip` com cores para letra correta, presente e ausente.
- **API serverless (Cloudflare Pages Functions):** `functions/api/`. A palavra do dia é sorteada no servidor por `hash(WORD_SALT + data)`, e a lista de palavras fica em `functions/lib/words.js`, fora de `public/`. O navegador só recebe o resultado de cada tentativa. A resposta só é revelada quando o jogo termina em derrota.
- **Anti-trapaça (D1):** cada tentativa é gravada em `guesses` com chave `(user_id, day, n)`. O limite de seis e o estado do dia vêm do banco, então recarregar a página não devolve tentativas. Estatísticas (sequência e distribuição) são calculadas a partir de `games`.
- **Login:** OAuth2 do Discord (`identify`), importando id, nome e avatar. Sessão opaca em cookie `__Host-session` (só o hash fica no D1) e `state` anti-CSRF em cookie.

## Configuração no Cloudflare
1. Pages conectado a este repositório, build vazio, saída `public`.
2. Banco D1 com `migrations/0001_init.sql`, ligado ao projeto com o nome de binding `DB`.
3. Variáveis (Secrets): `DISCORD_CLIENT_ID`, `DISCORD_CLIENT_SECRET`, `WORD_SALT` (obrigatório; texto longo e secreto).
4. No Discord Developer Portal, em Redirects: `https://SEU-PROJETO.pages.dev/api/auth/callback`.

## Testes
`node --test`

## Agentes
Veja [docs/AGENTES.md](docs/AGENTES.md). Os skills estão em `skills/`.

## Licença
MIT. Veja [LICENSE](LICENSE).
