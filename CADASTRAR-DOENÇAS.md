Como admin eu desejo cadastrar doenças para registro das crianças
## Cenário 1 - Cadastrar Criança com Doenças
| INFORMAÇÃO |   RESULTADO ESPERADO |
|------------|-----------------------|
| DADO QUE:  |O usuário esteja autenticado.|
| E:          |Não exista a criança cadastrada no sistema.|
| QUANDO:    |Administrador cadastrar uma nova criança, com doenças.|
| ENTÃO:      |Deve registrar as informações para futuras consultas.|

## Cenário 2 - Cadastrar Criança sem Doenças
| INFORMAÇÃO |   RESULTADO ESPERADO |
|------------|-----------------------|
| DADO QUE:  |O usuário esteja autenticado.|
| E:          |Não exista a criança cadastrada no sistema.|
| QUANDO:    |Administrador cadastrar uma nova criança, sem informar doenças.|
| ENTÃO:      |Deve registrar as informações para futuras consultas.|

## Cenário 3 - Editar Criança com Doenças
| INFORMAÇÃO |   RESULTADO ESPERADO |
|------------|-----------------------|
| DADO QUE:  |O usuário esteja autenticado.|
| E:          |Exista a criança cadastrada no sistema.|
| QUANDO:    |Administrador pesquisar uma criança, pelo nome.|
| ENTÃO:      |Deve editar crianças cadastrada.|

## Cenário 4 - Excluir criança com doenças
| INFORMAÇÃO |   RESULTADO ESPERADO |
|------------|-----------------------|
| DADO QUE:  |O usuário esteja autenticado.|
| E:          |Exista a criança cadastrada no sistema.|
| QUANDO:    |Administrador excluir uma criança, pelo nome.|
| ENTÃO:      |Deve excluir os registros da criança|
