## DESCRIÇÃO
Efetua a mudança de turma.

## ATORE(S)
 - Secretária

## PRÉ-CONDIÇÕES
 - Cadastrar Aluno
 - Cadastrar Turma

## FLUXO PRINCIPAL
 1. Usuário acessa a tela de enturmação
 2. Sistema mostra a seleção de turmas (apenas do ano letivo atual)
 3. Usuário seleciona turma desejada
 4. Sistema vai exibir alunos já enturmados naquela turma (se houver)
 5. Usuário seleciona consulta de alunos
 6. Sistema exibe tela de consulta de alunos daquele curso
 7. Usuário seleciona aluno a ser cancelado da enturmação anterior
 8. Usuário cancela as mensalidades vinculadas.
 9. [**Enturmar Aluno**](https://github.com/danyeldosreis/ERPS-TRABALHOS/wiki/Enturmar-Aluno)
 10. Usuário opcionalmente gerar as mensalidades do aluno para o ano todo.
 11. Usuário deve escolher se deseja imprimir o carnê do aluno ou se deve envia-lo por e-mail.
 

## FLUXOS ALTERNATIVOS
Fluxo alternativo - Passo 10, Passo 11 (Gerar mensalidade)

 1. Usuário seleciona se o aluno vai querer gerar as mensalidades
 2. O sistema mostra em tela a opção enviar o carnê por e-mail ou imprimir.
 3. O aluno pode não querer gerar as mensalidades.

## ESTRUTURA DE DADOS
MUDANÇA DE TURMA
 1. TURMA
 2. ALUNO
 3. DATA
 4. FUNCIONARIO

