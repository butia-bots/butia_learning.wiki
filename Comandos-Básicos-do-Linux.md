# Sobre o guia
Este guia destina-se a pessoas que estão iniciando no uso do terminal linux. O terminal linux é uma interface de linha de comando que fornece acesso ao sistema operacional através de comandos. Ele é amplamente utilizado por desenvolvedores, administradores de sistemas e pessoas que desejam automatizar tarefas.

Confira o video tutorial em nosso canal do youtube [clique aqui](https://drive.google.com/file/d/1r6AnfoGW_Xye9xVQtRVNrCgW1KdxHqSE/view?usp=share_link).

### Acessando o Terminal
Antes de começar a usar os comandos, você precisa abrir o terminal. O terminal pode ser aberto a partir do menu Aplicativos ou usando o atalho de teclado (Ctrl + Alt + T em muitas distribuições).

### Navegando no sistema de arquivos
Uma das tarefas mais comuns no terminal é navegar no sistema de arquivos. O comando ls (list) exibe todos os arquivos e diretórios dentro do diretório atual:

```
ls
```

Para mudar para outro diretório, use o comando cd (change directory), seguido pelo nome do diretório:

```
cd nome_do_diretório
```
Para voltar ao diretório anterior, use o comando cd ..:

```
cd ..
```

### Criando e excluindo arquivos e diretórios
Para criar um novo diretório, use o comando mkdir (make directory), seguido pelo nome do diretório:

```
mkdir nome_do_diretório
```

Para excluir um diretório, use o comando rmdir (remove directory), seguido pelo nome do diretório:

```
rmdir nome_do_diretório
```

Para criar um novo arquivo, use o comando touch, seguido pelo nome do arquivo:

```
touch nome_do_arquivo
```

Para excluir um arquivo, use o comando rm (remove), seguido pelo nome do arquivo:

### Visualizando o conteúdo de um arquivo

Para visualizar o conteúdo de um arquivo, use o comando cat, seguido pelo nome do arquivo:

```
cat nome_do_arquivo
```

### Buscando arquivos e pastas

Para procurar arquivos e diretórios, use o comando find, seguido pelo nome do arquivo ou diretório e o caminho a ser pesquisado:

```
find nome_do_arquivo caminho
```