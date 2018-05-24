## Cenário 1 - Cadastrar Turma
| INFORMAÇÃO |   RESULTADO ESPERADO |
|------------|-----------------------|
| DADO QUE:  |O usuário esteja autenticado.|
| E:          |Não exista uma turma cadastrada.|
| QUANDO:    |Administrador cadastrar uma nova turma.|
| ENTÃO:      |Deve registrar as informações para futuras consultas.|

## Cenário 2 - Editar Turma
| INFORMAÇÃO |   RESULTADO ESPERADO |
|------------|-----------------------|
| DADO QUE:  |O usuário esteja autenticado.|
| E:          |Exista uma turma cadastrada no sistema.|
| QUANDO:    |Administrador pesquisar uma turma pela descrição.|
| ENTÃO:      |Deve registrar as informações para futuras consultas.|

## Cenário 3 - Excluir turma
| INFORMAÇÃO |   RESULTADO ESPERADO |
|------------|-----------------------|
| DADO QUE:  |O usuário esteja autenticado.|
| E:          |Exista uma turma cadastrada.|
| QUANDO:    |Administrador exclui uma turma pela descrição.|
| ENTÃO:      |Deve excluir os registro da turma.|
