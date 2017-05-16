## DESCRIÇÃO

Efetuar o cadastro do professor no sistema

## ATORES

Secretária

## PRÉ-CONDIÇÕES

1. Cadastro de turma
2. Cadastro de disciplina

## FLUXO PRINCIPAL

* Usuário acessa o cadastro de professores
* Sistema exibe os professores já cadastrados (exibir todos os campos do cadastro)
* Usuário seleciona opção "INCLUIR"
* Sistema exibe a tela de cadastro de professores, com os seguintes campos: NOME, CPF, TURNOS, DISCIPLINA
* Usuário preenche todos os campos e clica em "SALVAR"
* Sistema valida as informações de acordo com as regras: RN1
* Sistema exibe mensagem de sucesso "Professor salvo com sucesso"

## FLUXOS ALTERNATIVOS

### Nome do cpf do professor duplicado

* Sistema valida regra de negócio RN1
* Sistema exibe mensagem "Já existe esse cpf de professor cadastrado"

## ESTRUTURA DE DADOS

### PROFESSOR

1. NOME
2. TURNOS
3. DISCIPLINA

## REGRAS DE NEGÓCIO

(RN1) Validar o cpf do professor

* O sistema não deve permitir o cadastro de cpf já existente