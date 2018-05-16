Como usuario eu desejo me logar no sistema para acessá-lo
## Cenário 1 - Todos campos validos
| INFORMAÇÃO |   RESULTADO ESPERADO |
|------------|-----------------------|
| DADO QUE:  |O usuário esteja autenticando.|
| E:          |Preencha todas informações.|
| QUANDO:    |Os dados sejam válidos.|
| ENTÃO:      |O usuário consegue logar no sistema.|

## Cenário 2 - Editar criança com pais e endereço
| INFORMAÇÃO |   RESULTADO ESPERADO |
|------------|-----------------------|
| DADO QUE:  |O usuário esteja autenticado.|
| E:          |Exista a criança cadastrada no sistema.|
| QUANDO:    |Administrador pesquisar uma criança, pelo nome.|
| ENTÃO:      |Deve registrar as informações para futuras consultas.|

## Cenário 3 - Excluir criança com pais e endereço
| INFORMAÇÃO |   RESULTADO ESPERADO |
|------------|-----------------------|
| DADO QUE:  |O usuário esteja autenticado.|
| E:          |Exista a criança cadastrada no sistema.|
| QUANDO:    |Administrador excluir uma criança, pelo nome.|
| ENTÃO:      |Deve excluir os registro da criança junto com pais e endereço.|
