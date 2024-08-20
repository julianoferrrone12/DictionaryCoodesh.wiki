O projeto de alto nível de uma aplicação web para gerenciar um dicionário online é composto por três componentes principais: Interface do Usuário (UI), API e Banco de Dados. A seguir, apresento uma descrição mais detalhada de cada um desses aspectos:

🖥️ Interface do Usuário (UI)
A Interface do Usuário (UI) é responsável por criar uma experiência interativa para os usuários da aplicação. Isso inclui cadastro e login de usuários, exibição de palavras, a funcionalidade para favoritar e desfavoritar palavras, bem como o acesso à lista de palavras visualizadas. O objetivo é proporcionar uma interface intuitiva e amigável que facilite a interação com o dicionário online.

* Componentes UI incluem:

  * Campos de textos para criar/logar usuário.
  * Botão para cadastrar/logar.
  * Lista de palavras.
  * A palavra é um botão para mostrar mais detalhes.
  * Botão para favoritar/desfavoritar palavras.
  * Botao para reproduzir a fonética da palavra.
  * **Sistema de busca dinâmica** pela palavra.
  * Abas de Palavras, Favoritas e Histórico
  * Sistema de paginação com número máximo de elementos por página e numero de páginas.
  * Botão para visualizar informações do usuário

* Interações com a aplicação:

  * Usuário clica em uma palavra para visualizar mais detalhes.
  * Usuário visualiza uma lista das palavras do dicionário.
  * Usuário pode clicar para favoritar/desfavoritar uma tarefa.
  * Usuário pode cadastrar/logar usuário.
  * Usuário pode clicar para visualizar as informações de seu usuário.
  * Usuário pode selecionar por qual página ele quer navegar.

* Design

Na idealização e construção do design da aplicação foi utilizada como inspiração a própria identidade visual da Keevo. Tanto as cores e tipografia, quanto a logo, que recebeu uma releitura que faz alusão à original, foram cuidadosamente escolhidos para manter a essência dos softwares desenvolvidos pela empresa, garantindo uma experiência visual consistente e alinhada com a marca.

<p align="center">
  <img src="https://github.com/user-attachments/assets/83e94b82-e343-4888-b9a6-7fbc88494bcb" >
</p>

## 🌐 API

* A Api é responsável por gerenciar os requests e responses entre o cliente (user's browser) e o banco de dados.

* A Api foi construída para lidar com um CRUD (Create, Read, Update, Delete) para manipular as tarefas.

* Utiliza o **Swagger** para a documentação e teste da Api.

* Utiliza o **Docker** para a conteinerização da Api e do banco de dados.

* Interações com a Api:

  * Recebendo da parte do cliente requisições get, post, put, ou delete para manipular as tarefas.
  * Lidando com as operações correspondentes no banco de dados (e.g., inserindo uma nova tarefa, deletando uma tarefa, etc), e retornando as respostas proporcionais.

## 🗄️ Banco de Dados

* O banco de dados armazena todas as tarefas salvas com base no data model.

* Utilizando um banco de dados relacional como o PostgreSQL

* Interações com o Banco de dados:

  * Armazenando novas tarefas criadas pelo usuário.
  * Retornando as tarefas salvas pelo usuário em sua interface.
  * Deletando ou editando as notas quando solicitado pelo usuário.
