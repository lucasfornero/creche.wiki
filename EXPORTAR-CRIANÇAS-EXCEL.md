Como admin desejo exportar Lista de Crianças cadastradas, em Excel, para maior controle.
## Cenário 1 - Exportar excel tabelado
| INFORMAÇÃO |   RESULTADO ESPERADO |
|------------|-----------------------|
| DADO QUE:  |O usuário esteja autenticado.|
| E:          |Exista crianças cadastradas.|
| QUANDO:    |Administrador exporta relatório conforme critérios.|
| E:          |Imputa separador de coluna como "semicolon".|
| ENTÃO:      |Deve exportar em excel as crianças cadastradas já tabeladas.|

## Cenário 2 - Exportar excel não tabelado
| INFORMAÇÃO |   RESULTADO ESPERADO |
|------------|-----------------------|
| DADO QUE:  |O usuário esteja autenticado.|
| E:          |Exista crianças cadastradas.|
| QUANDO:    |Administrador exporta relatório conforme critérios.|
| E:          |Não preencher separador de colunas.|
| ENTÃO:      |Deve exportar em excel as crianças cadastradas não tabeladas.|

## Cenário 3 - Exportar excel critérios
| INFORMAÇÃO |   RESULTADO ESPERADO |
|------------|-----------------------|
| DADO QUE:  |O usuário esteja autenticado.|
| E:          |Exista crianças cadastradas.|
| QUANDO:    |Administrador exporta relatório conforme critérios desejados pelos check-box.|
| ENTÃO:      |Deve exportar em excel as crianças cadastradas conforme filtro.|
