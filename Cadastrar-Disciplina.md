## DESCRIÇÃO

Efetuar cadastro das disciplinas no sistema

## ATORES

Secretária

## PRÉ-CONDIÇÕES

1. Cadastro de curso
2. Cadastro de disciplina

## FLUXO PRINCIPAL

* Usuário acessa o cadastro de disciplina
* Sistema exibe as disciplinas já cadastradas (exibir todos os campos do cadastro)
* Usuário seleciona opção "INCLUIR"
* Sistema exibe a tela de cadastro de disciplina, com os seguintes campos: NOME, TURNO, CURSO, ANO, DISCIPLINA
* Usuário preenche todos os campos e clica em "SALVAR"
* Sistema valida as informações de acordo com as regras: RN1, RN2
* Sistema exibe mensagem de sucesso "Disciplina salva com sucesso"

## FLUXOS ALTERNATIVOS

### Nome da disciplina duplicado

* Sistema valida regra de negócio RN1
* Sistema exibe mensagem "Já existe disciplina com o mesmo nome"


## ESTRUTURA DE DADOS

### DISCIPLINA

1. NOME
2. TURNO
3. CURSO
4. ANO LETIVO
5. ALUNO

## REGRAS DE NEGÓCIO

(RN1) Validar o nome da disciplina

* O sistema não deve permitir o cadastro de disciplina com um nome já existente

(RN2) Validar a duplicidade de curso/ano/disciplina

* O sistema deve permitir cadastro de uma única disciplina para o aluno no ano
