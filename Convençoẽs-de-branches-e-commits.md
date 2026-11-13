# Convenções de branches e commits
## Objetivo
Padronizar a criação de branches e as mensagens dos commits no DevStudy Hub.

## Convenções de branches
Utilizamos nomes que identificam a finalidade de cada alteração:

Prefixo | Finalidade | Exemplo
|------- | ------------ |--------|
Feature/ | Nova funcionalidade | feature/3-pagina
docs/ | Documentação | docs/parte-6-readme
exercicio/ | Prática de comandos Git | exercicio/5-stash

## Conveções 
As mensagens devem ser curtas, claras e descrever a alteração realizada
Exemplos utilizados no projeto:
- configura regras do gitignore
- Implementa interação das categorias de estudo
- Adiciona links dos relatóŕios na página inicial
- Atualiza documentação principal do DevStudy Hub

## Boas práticas 
- criar branches a partir da main atualizada
- Evitar mensagens genéricas como update ou alterações
- Revisar o diff antes de abrir uma Pull request
- Realizar o merge somente após conferir os arquivos
- Excluir branches remotas integradas quanbdo apropriado