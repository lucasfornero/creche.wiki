Como usuario eu desejo me logar no sistema para acessá-lo
## Cenário 1 - Todos campos validos
| INFORMAÇÃO |   RESULTADO ESPERADO |
|------------|-----------------------|
| DADO QUE:  |O usuário esteja autenticando.|
| E:          |Preencha todas informações.|
| QUANDO:    |Os dados sejam válidos.|
| ENTÃO:      |O usuário consegue logar no sistema.|

## Cenário 2 - Campos inválidos
| INFORMAÇÃO |   RESULTADO ESPERADO |
|------------|-----------------------|
| DADO QUE:  |O usuário esteja autenticando.|
| E:          |Preencha todas informações.|
| QUANDO:    |Os dados não sejam válidos.|
| ENTÃO:      |Mensagem ERRO: USUÁRIO OU SENHA INVÁLIDO.|


## Cenário 3 - Usuário e senha não preenchido
| INFORMAÇÃO |   RESULTADO ESPERADO |
|------------|-----------------------|
| DADO QUE:  |O usuário esteja autenticando.|
| E:          |For preencher os campos.|
| QUANDO:    |O usuário ou a senha não esteja preenchido.|
| ENTÃO:      |Mensagem ERRO: USUÁRIO OU SENHA INVÁLIDO.|