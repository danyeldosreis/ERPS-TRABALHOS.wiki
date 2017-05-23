## DESCRIÇÃO

Efetuar o cadastro do responsável no sistema

## ATORES

Secretária

## PRÉ-CONDIÇÕES

1. Cadastro de curso

## FLUXO PRINCIPAL

* Usuário acessa o cadastro dos responsáveis
* Sistema exibe os responsáveis já cadastrados (exibir todos os campos do cadastro)
* Usuário seleciona opção "INCLUIR"
* Sistema exibe a tela de cadastro de responsáveis, com os seguintes campos: NOME, CPF, NOME DO RESPONSÁVEL, TELEFONE, ENDEREÇO
* Usuário preenche todos os campos e clica em "SALVAR"
* Sistema valida as informações de acordo com as regras: RN1
* Sistema exibe mensagem de sucesso "Professor salvo com sucesso"


## FLUXOS ALTERNATIVOS

### CPF do responsável duplicado

* Sistema valida regra de negócio RN1 
* Sistema exibe mensagem "Já existe professor com o mesmo CPF"

## ESTRUTURA DE DADOS

### RESPONSÁVEL

1. NOME
2. CPF
3. NOME DO RESPONSÁVEL
4. TELEFONE
5. ENDEREÇO

## REGRAS DE NEGÓCIO

(RN1) Validar o CPF do responsável

* O sistema não deve permitir o cadastro de professores com um CPF já existente
