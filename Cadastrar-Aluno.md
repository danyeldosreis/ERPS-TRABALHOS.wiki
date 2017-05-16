## DESCRIÇÃO

Efetuar o cadastro do aluno no sistema

## ATORES

Secretária

## PRÉ-CONDIÇÕES

1. Cadastro de disciplina
2. Cadastro do responsável

## FLUXO PRINCIPAL

* Usuário acessa o cadastro de alunos
* Sistema exibe os alunos já cadastradas (exibir todos os campos do cadastro)
* Usuário seleciona opção "INCLUIR"
* Sistema exibe a tela de cadastro de alunos, com os seguintes campos: NOME, CPF, TURNO, ANO, DISCIPLINAS
* Usuário preenche todos os campos e clica em "SALVAR"
* Sistema valida as informações de acordo com as regras: RN1
* Sistema exibe mensagem de sucesso "Aluno salvo com sucesso"

## FLUXOS ALTERNATIVOS

### CPF do aluno duplicado

* Sistema valida regra de negócio RN1
* Sistema exibe mensagem "Já existe cpf cadastrado"

## ESTRUTURA DE DADOS

### ALUNO

1. NOME
2. TURNO
3. CURSO
4. DISCIPLINA
5. ANO LETIVO

## REGRAS DE NEGÓCIO

(RN1) Validar o cpf do aluno

* O sistema não deve permitir o cadastro de cpf duplicado