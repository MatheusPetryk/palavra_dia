# Palavra do Dia

Jogo de adivinhação de palavras de cinco letras, com seis tentativas por dia e login obrigatório via Discord. Projeto de recuperação da turma 2C.

**Chave única do projeto:** `E26-2C-DAA8-8F52-D9C3-C33F`

**Site online:** https://palavra-dia.pages.dev

**Repositório:** https://github.com/MatheusPetryk/palavra_dia

## Como funciona

- **Interface:** HTML5, CSS3 e JavaScript puro, sem frameworks. A grade de letras e o teclado virtual são criados diretamente no DOM (`public/app.js`). Animações em CSS: `pop` ao digitar, `shake` em caso de erro e `flip` com cores para letra correta, presente na posição errada ou ausente.
- **API serverless (Cloudflare Pages Functions):** fica em `functions/api/`. A palavra do dia é sorteada no servidor por `hash(WORD_SALT + data)`, usando a data de Brasília. A lista de palavras fica em `functions/lib/words.js`, fora de `public/`. O navegador recebe apenas o resultado de cada tentativa, e a resposta só é revelada quando o jogador perde.
- **Anti-trapaça (Cloudflare D1):** cada tentativa é gravada na tabela `guesses` com chave `(user_id, day, n)`. O limite de seis tentativas e o estado do dia vêm sempre do banco, então recarregar a página não devolve tentativas. Estatísticas (sequência de vitórias e distribuição de tentativas) são calculadas a partir da tabela `games`.
- **Login:** OAuth2 do Discord (escopo `identify`), importando o id do usuário, o nome de usuário, o nome de exibição e o avatar. A sessão é um token opaco em cookie `__Host-session` (só o hash fica no D1), e o `state` anti-CSRF fica em outro cookie.

## Estrutura

| Pasta | Conteúdo |
|---|---|
| `public/` | Interface (HTML, CSS e JavaScript) |
| `functions/` | API serverless e regras de negócio |
| `migrations/` | Criação das tabelas do D1 |
| `tests/` | Testes automatizados |
| `docs/` | Documento dos agentes e do harness |
| `skills/` | Skills usados pelos agentes |

## Configuração no Cloudflare

1. Criar um projeto no Pages conectado a este repositório, sem comando de build e com diretório de saída `public`.
2. Criar um banco D1 e executar `migrations/0001_init.sql` no console. Ligá-lo ao projeto com o nome de binding `DB`.
3. Definir as variáveis (Secrets): `DISCORD_CLIENT_ID`, `DISCORD_CLIENT_SECRET` e `WORD_SALT`. A `WORD_SALT` é obrigatória e deve ser um texto longo e secreto.
4. No Discord Developer Portal, adicionar em Redirects: `https://palavra-dia.pages.dev/api/auth/discord/callback`.

## Testes

```
node --test
```

Requer Node.js 22 ou superior. Os testes cobrem a avaliação das letras, as estatísticas e a API completa (login, limite de seis tentativas, bloqueio após o fim do jogo e ausência da resposta nas respostas da API), usando um banco SQLite em memória no lugar do D1.

## Limitações

O jogo aceita qualquer palavra de cinco letras e não consulta um dicionário. A lista de respostas possíveis é pequena.

## Agentes

O documento [docs/AGENTES.md](docs/AGENTES.md) explica os agentes usados, o harness e como cada skill foi aplicado. Os arquivos dos skills estão em [skills/](skills/).

## Licença

MIT. Veja [LICENSE](LICENSE).
