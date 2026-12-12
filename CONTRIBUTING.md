# Como se contribui

As regras comuns a todos os repositórios da organização REALESTUDO-DEV. Um repositório pode ter as suas, mais estritas, e nesse caso valem as dele.

## Issues

- O trabalho começa numa issue. Escolha o formulário do tipo: Bug, Feature, Task ou Vulnerability.
- Não escreva dados pessoais, dados dos clientes nem segredos. Uma vulnerabilidade regista-se sem pormenores de exploração (`SECURITY.md`).
- A prioridade e os outros campos preenchem-se na triagem.

## Ramos e Pull Requests

1. **Tudo entra por Pull Request.** Não há commits diretos no ramo principal.
2. **Um ramo por tarefa,** a partir do ramo principal, ou do ramo que o repositório disser. No ramo da tarefa, o commit e o push são livres.
3. **O Pull Request liga-se à issue:** «Fixes #n» fecha-a com o merge, quando vai para o ramo principal; «Refs #n» só a menciona.
4. **Não há merge automático.** Abrir o Pull Request e o merge fazem-se a pedido do responsável, e o merge é o registo da aprovação.
5. **O ramo entra inteiro no merge.** Com o trabalho acabado, diz-se «Pronto para merge», com o número do Pull Request e o último commit do ramo. Daí em diante, nada se grava no ramo sem aviso.
6. **O histórico do ramo principal não se reescreve:** nunca force push. Os ganchos locais não se contornam: nunca `--no-verify`.
7. **Depois do merge,** o ramo apaga-se à mão.

## Commits

Cada repositório diz como se escrevem as mensagens, no seu `CONTRIBUTING.md`, `CLAUDE.md` ou `AGENTS.md`. Num merge por squash, a mensagem é o título e a descrição do Pull Request.
