## DESCRIÇÃO
Efetua a inclusão do aluno em uma turma.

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
 7. Usuário seleciona aluno(s) a serem enturmados e clica no botão enturmar
 8. Validar RN1 (Validar limite de alunos por turma)
 9. Validar RN2 (Validar dependências da biblioteca)
 10. Validar RN3 (Validar dependências financeiras)
 11. Sistema fecha a tela de consulta de alunos
 12. Sistema vai atualizar a tela de enturmação 13.Sistema atualiza o total de alunos matriculadosna qual o aluno será enturmado
 13. Usuário seleciona o(s) aluno(s) a ser enturmado
 14. Usuário clica em "ENTURMAR"
 15. Sistema valida as informações de acordo com as regras: RN1
 16. Sistema exibe mensagem de sucesso "Aluno(s) enturmado com sucesso"

## FLUXOS ALTERNATIVOS
Fluxo alternativo - Passo 8 (Validar limite de alunos por turma)

 1. Usuário seleciona mais alunos do que permitido no cadastro da turma
 2. O sistema exibe mensagem "Limite de turma ultrapassado"
 3. O sistema NÃO efetua enturmação

## ESTRUTURA DE DADOS
ENTURMACAO
 1. TURMA
 2. ALUNO
 3. DATA
 4. FUNCIONARIO

## REGRAS DE NEGÓCIO
(RN1) Validar limite de alunos por turma
 - Sistema deve consultar o limite de alunos por turma
 - Se o limite for ultrapassado, não permitir enturmação
(RN2) Validar dependências da biblioteca
 - Sistema não deve permitir enturmação de alunos que possuem débitos na bibilioteca
(RN3) Validar dependências financeiras
 - Sistema não deve permitir enturmação de alunos que possuem débitos financeiros
