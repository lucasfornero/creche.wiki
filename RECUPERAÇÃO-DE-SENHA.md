Como usuário quero solicitar recuperação de senha Caso tenha esquecido.
## Cenário 1 - Todos campos validos
| INFORMAÇÃO |   RESULTADO ESPERADO |
|------------|-----------------------|
| DADO QUE:  |O usuário esteja solicitando recuperação senha.|
| E:          |Preencha todas informações.|
| QUANDO:    |Os dados sejam válidos.|
| ENTÃO:      |O sistema envia um senha temporária para o e-mail informado.|

## Cenário 2 - Campos inválidos
| INFORMAÇÃO |   RESULTADO ESPERADO |
|------------|-----------------------|
| DADO QUE:  |O usuário esteja solicitando recuperação senha.|
| E:          |Preencha todas informações.|
| QUANDO:    |Os dados não sejam válidos.|
| ENTÃO:      |Mensagem ERRO: EMAIL NÃO CADASTRADO.|