# Mesclando Branches

A finalidade de mesclar Branches é na verdade unir o histórico de desenvolvimento de duas linhas de trabalho distintas. Em termos práticos serve para integrar trabalhos paralelos em um único fluxo de desenvolvimento, sem perder o histórico.

## 🪡 Mesclando após baixar seu repositório

O seguinte comando serve para ir até a branch **main** e mesclar com a sua branch:

```
git checkout main
git merge (minha-branch)
```
**Obs.:** Isso incorpora os commits de [minha-branch]() na branch main.

## Merge abortado

Caso queira cancelar um merge em andamento:

```
git merge --abort
```
**Atenção:** Sempre faça checkout para a branch de destino antes de rodar o merge.

## <span style="color: #fff; text-shadow: 0 0 10px #fff, 0 0 20px #ff00de, 0 0 30px #ff00de, 0 0 40px #ff00de;">  Merge -> Conflitos...!!!
</span>

Um merge pode dar conflitos caso você e sua equipe não estejam alinhados, pois se dois programadores realizarem alterações em:

- Arquivos de códigos: alteração em funções dentro do código;
- Arquivos de configuração/documentação: modificarem arquivos .md, .json, .yaml;
- Conflitos de histórico: se os commits não forem reescritos o Git pode desalinhar;
- Conflitos de exclusão/adição: em uma você excluiu e na outra adicionou, ele não saberá qual opção você vai querer.

**Obs.:** Nesses casos você precisa resolver **manualmente** tais conflitos.