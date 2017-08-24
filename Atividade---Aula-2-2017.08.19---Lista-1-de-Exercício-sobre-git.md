**Engenharia de Software – Leitura de Software**

**Docente: Prof. Fábio Nogueira de Lucena**

**Discente:  Christiano Teixeira de Matos [201108175]**


                                      

### Git (exercícios – Lista 1)

1. Qual o comando para obter a versão instalada do Git?

R: git version 
2. Qual o efeito da execução de cada um dos comandos abaixo?

a) git config -l = Se executado fora de qualquer repositório listará todas as configurações globais. E ao estar dentro de algum repositório, listará as configurações do repositório específico. 

b) git mv a.txt b.txt =  Renomeia os arquivos, onde a.txt é o arquivo de origem e o b.txt é o arquivo destino. 

c) git reset –hard = Reinicia o índice e a árvore de trabalho. 

d) git log -27 = Lista os últimos 27 commits feitos no repositório. 

e) git help = Exibi informações de ajuda sobre o git.

f) git help reset = Exibi o browser com informações sobre o comando especifico, no caso o comando reset. 

g) git add –all = Atualize o índice não apenas onde a árvore de trabalho possui um arquivo correspondente, mas também onde o índice já possui uma entrada. 

h) git add -u = Atualize o índice exatamente onde já possui uma entrada correspondente a <pathpec>. 

3. O fluxo “clássico” de interação com o Git é algo como “alterar um ou mais arquivos”, “acrescentar essas mudanças para serem contemplados no próximo commit” e, finalmente, executar um “commit”. Quais os comandos necessários para realizar os dois últimos “passos” desse fluxo?

R: git status => git add <. / .nome_do_arquivo.extensão do arquivo / .extensão do arquivo> => git commit <-m “mensagem significativa sobre o commit”>.

4. Qual o comando deve ser executado para identificar o que foi alterado desde o último “commit”?

 R: git diff ou o git log -p

5. Em um dado repositório, arquivos simplesmente copiados para lá, ou seja, untracked, podem ser exibidos/identificados com que comando?

R: git status

6. Qual o comando para efetuar um commit?

R: git commit –m “mensagem significativa sobre o commit”

5. Qual o comando que devemos empregar para descartar mudanças ocorridas no arquivo teste.txt, por exemplo?
R: git checkout -- <nome do arquivo>
6. O que deve ser feito para que um determinado diretório do seu repositório seja ignorado pelo Git? Faça uma busca por .gitignore.
R: Deve-se acrescentar o nome do diretório antecedido pelo * (asterisco) dentro do arquivo .gitignore. 
7. O que acontece se o seu repositório local for acidentalmente cd removido?
R: 
8. Como clonar um repositório remoto?
R: Utilizando o comando git clone <endereço do repositório> dentro do diretório que deseja fazer o clone do repositório. 
9. Em alguns cenários git log pode produzir extensos resultados. Se houver interesse em visualizar o histórico de um repositório, onde cada mudança é fornecida exatamente em uma única linha, qual o comando que deve ser empregado?
R: git log -- pretty=oneline
10. Em qual arquivo o Git armazena informações de configuração empregadas por usuário?
R:  ~/.gitconfig
11. Qual o comando para criar um repositório local?
R: git init
12. Qual o nome do diretório criado pelo Git quando se executa o comando git init?
R: .git
13. Qual o comando para adicionar todos os arquivos modificados? (Aqueles para os quais git status identificam como modified?)
R: git add . 
14. O Git faz uso do valor de hash conhecido por SHA1. O que isto significa? Qual o propósito? O que é SHA1?
R: Significa que é impossível mudar o conteúdo de qualquer arquivo ou diretório sem que o Git tenha conhecimento. Seu propósito é que você não pode perder informação em trânsito ou ter arquivos corrompidos sem que o Git seja capaz de detectar. SHA1 é uma string de 40 caracteres composta de caracteres hexadecimais (0-9 e a-f) que é calculado a partir do conteúdo de um arquivo ou estrutura de um diretório no Git. 
15. Qual a palavra para indicar o último commit em vez do valor de hash SHA1 correspondente?
R: Checksum
16. Quando se cria dois arquivos usando um editor de texto qualquer e, na sequência, executamos o comando git add -u, os dois arquivos criados passam de untracked para new file?

17. Qual o efeito da execução dos dois comandos abaixo, nesta ordem, em um dado repositório?
git reset --soft HEAD~1
git reset –hard

R: No caso do primeiro comando você ira desfazer o último commit, mas as alterações no arquivo permanecerão em sua árvore trabalhadora. No segundo comando 

18. Após o emprego de um ambiente integrado de desenvolvimento (IDE), é comum a criação de arquivos e diretórios. Qual o comando que podemos empregar para remover arquivos e diretórios untracked?
R: git rm
19. Qual o nome do arquivo no qual podemos inserir a indicação para o Git de arquivos e diretórios a serem ignorados?
R: .gitignore
20. Quando se cria o arquivo MinhaClasse.class em um dado diretório e desejamos que o Git ignore não apenas este, mas arquivos .class em geral, por todos os membros de uma equipe que estão contribuindo com um dado projeto?
R: É só adicionar o nome .class no arquivo gitignore. 
21. jQuery é uma famosa biblioteca em JavaScript. Consulte detalhes em http://jquery.com. O repositório Git correspondente encontra-se disponível em https://github.com/jquery/jquery.git. Faça o clone deste repositório jqueryrepo.
22. No repositório jqueryrepo, criado no passo anterior, qual o efeito do comando 
git shortlog -sne?
R: Ele apresenta a lista dos contribuintes do repositório jqueryrepo. 
23. No repositório jqueryrepo, qual o efeito de git remote -v?
R: Apresenta o conjunto de repositórios rastreados. 
24. Um repositório Git pode ser etiquetado ao longo do tempo. Ou seja, commits específicos podem ser “marcados” ou “etiquetados” para facilitar referências posteriores. Para listar todas as “etiquetas” (tags) estabelecidas para um dado repositório, qual comando deve ser executado?
R: git tag
25. Caso um dato repositório retorne muitas “marcas” ou “etiquetas” para o comando git tag, como retornar apenas aquelas que atendem a determinado padrão, por exemplo, iniciadas por 2.0?
R: git tag -2 ‘v2.0*’
26. Qual o efeito do comando git tag -a 3.4-gold -m “minha versão ouro”?
27. Após executado o comando acima, qual o efeito de git show 3.4-gold?
28. O que o comando git push origin 3.4-gold teria como efeito?
29. Após executar um commit, qual o efeito de git commit --amend?
R: esse comando pega sua área de seleção e a utiliza no commit.
30. Após executar git add x.txt, qual o efeito de git reset HEAD x.txt?
31. Após alterar o conteúdo de um arquivo committed em passo anterior, qual o efeito do comando git checkout -- a.txt?
32. Qual a diferença entre os comandos git reset HEAD x.txt e git checkout -- a.txt?