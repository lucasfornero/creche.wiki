Como admin eu desejo cadastrar medicações para registro das crianças
## Cenário 1 - Cadastrar criança com uso de medicamento
| INFORMAÇÃO |   RESULTADO ESPERADO |
|------------|-----------------------|
| DADO QUE:  |O usuário esteja autenticado.|
| E:          |Não exista a criança cadastrada no sistema.|
| QUANDO:    |Administrador cadastrar uma nova criança, com medicamento.|
| ENTÃO:      |Deve registrar as informações para futuras consultas.|

## Cenário 2 - Editar criança com uso de medicamento
| INFORMAÇÃO |   RESULTADO ESPERADO |
|------------|-----------------------|
| DADO QUE:  |O usuário esteja autenticado.|
| E:          |Exista a criança cadastrada no sistema.|
| QUANDO:    |Administrador pesquisar uma criança, pelo nome.|
| ENTÃO:      |Deve registrar as informações para futuras consultas.|

## Cenário 3 - Excluir criança com uso de medicamento
| INFORMAÇÃO |   RESULTADO ESPERADO |
|------------|-----------------------|
| DADO QUE:  |O usuário esteja autenticado.|
| E:          |Exista a criança cadastrada no sistema.|
| QUANDO:    |Administrador excluir uma criança, pelo nome.|
| ENTÃO:      |Deve excluir os registro da criança junto com pais e endereço.|
