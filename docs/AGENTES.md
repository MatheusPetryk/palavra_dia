Agentes, harness e skills

Projeto: Palavra do Dia (chave E26-2C-DAA8-8F52-D9C3-C33F) Aluno: Matheus da Cunha Petryk, turma 2C Data da execução dos agentes: 10/12/2026

Harness
Ferramenta: GitHub Copilot Free (Copilot Chat) no Visual Studio Code, em modo Agent.
Modelo: o modelo padrão do Copilot Free.
Isolamento: cada agente rodou em um chat novo, para que o skill de um não influenciasse o outro.
Agentes
#	Agente	Função	Skill (arquivo)
1	Construtor	Escreve e altera o código da interface, das Functions e do banco	skills/construtor-wordle/SKILL.md
2	Revisor de segurança	Revisa login, sessão, vazamento da resposta e regras no servidor, sem alterar código	skills/revisor-seguranca/SKILL.md
3	Testador e validador	Roda node --test, valida o código contra o checklist e lista o que conferir no site	skills/testador-validador/SKILL.md
Como os skills foram usados

Em cada chat novo, o conteúdo do SKILL.md do agente foi colado (e, no caso do Construtor, também anexado) na caixa de texto do Copilot, e logo abaixo foi escrita a tarefa. O agente trabalhou seguindo as regras do skill. Os três arquivos de skill estão na pasta skills/ deste repositório.

Registro de uso real

Todas as execuções ocorreram em 10/12/2026.

Agente	Tarefa pedida	Resultado
Construtor	No modal de Estatísticas (public/app.js, função showStats), adicionar a linha "Próxima palavra em HH:MM:SS", com contagem regressiva até a meia-noite de Brasília, atualizada a cada segundo e parada ao fechar o modal. Usar só JavaScript puro e DOM direto.	A contagem regressiva foi implementada. A mudança foi revisada no Source Control, enviada ao GitHub e publicada pelo Cloudflare. No site publicado, o modal de Estatísticas mostrou a contagem e o jogo continuou funcionando.
Revisor de segurança	Revisar functions/, public/ e migrations/ seguindo a lista do skill, sem alterar código, e gerar docs/relatorio-seguranca.md.	O relatório foi gerado: 5 dos 6 itens passaram. O item 5 foi marcado como alerta porque o agente viu a chave do trabalho no README e no rodapé. O aluno avaliou como falso positivo, pois essa chave é um identificador público exigido pelo enunciado, e registrou isso em uma nota no fim do relatório. Nenhum código foi alterado.
Testador e validador	Rodar node --test, validar o código contra o checklist do skill e listar o que conferir manualmente, sem alterar código, gerando docs/relatorio-testes.md.	Os 10 testes automatizados passaram, sem falhas (Node.js v24.15.0). O agente separou o que passou automaticamente do que dependia de conferência manual, e o aluno complementou o relatório com a conferência feita no site publicado.
Relatórios gerados pelos agentes
docs/relatorio-seguranca.md
docs/relatorio-testes.md