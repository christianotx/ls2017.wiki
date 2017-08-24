### **Aula 3 - 23.08.2017**
**Escreva a resposta na wiki de nome comandos:**

1 . Exibir o conteúdo de um arquivo, via linha de comandos, com as linhas numeradas.

    R: cat <nome do arquivo> -n

2 . Apresentar os nomes dos arquivos com a extensão .java, contidos em determinado diretório, em ordem decrescente do número de linhas.

    R: ls *.java

3 . Assumindo que todos os arquivos de teste possuem o sufixo Test.java, contar quantos desses arquivos estão presentes em um dado diretório.

    R: ls | wc -l <nome do arquivo.extensão>

4 . Listar todos os arquivos com a extensão .java que possuem a sequência de caracteres main.

    R. grep -r "main" *.java
