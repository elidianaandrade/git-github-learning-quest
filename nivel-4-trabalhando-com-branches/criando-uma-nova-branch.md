# Criando uma Nova Branch

Branches (ou “ramificações”) são usadas no Git para desenvolver funcionalidades, corrigir bugs ou testar ideias sem afetar o código principal (geralmente na branch `main` ou `master`).

## **Como criar uma nova branch**

Para criar uma nova branch, utilize o comando:

```bash
git branch nome-da-branch
```


     **Atenção:** Isso cria a nova branch, mas **não muda** para ela automaticamente.

Para que você consiga ir até uma nova branch já criada, utilize o comando:

```bash
git checkout (nome-da-branch)
```
**Só assim o git entenderá que você mudou de Branch.**

E se você quiser criar e já mudar de Branch, é só utilizar o comando:

 ```bash
git checkout -b (nome-da-branch)
```

**Obs.:** Note que se você mudar de Branch em seu computador, as pastas e arquivos também irão modificar, ou seja, qualquer alteração a partir de então será efetuada nessa nova Branch