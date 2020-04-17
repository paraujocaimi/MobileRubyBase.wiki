## Como gerar a estrutura inicial do projeto

1. Pela linha de comando na raiz do projeto escreva o comando a baixo, ele irá criar a estrutura de pastas, para a escrita do cenário

```
cucumber --init
``` 

## Gerar steps do cucumber

Após escrever a feature pela linha de comando rodar o seguinte comando 

 `
cucumber -t @tagdocenario
 `

Ao rodar este comando ele irá tentar rodar o cenário e ao identificar a falta de steps, ele irá gerar pelo console , sendo assim é só copiar e colar na tela classe de steps. 