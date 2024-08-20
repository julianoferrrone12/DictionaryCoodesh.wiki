O projeto de alto nível de uma aplicação web para gerenciar um dicionário online é composto por três componentes principais: Interface do Usuário (UI), API e Banco de Dados. A seguir, apresento uma descrição mais detalhada de cada um desses aspectos:

## 🖥️ Interface do Usuário (UI)

A Interface do Usuário (UI) é responsável por criar uma experiência interativa para os usuários da aplicação. Isso inclui cadastro e login de usuários, exibição de palavras, a funcionalidade para favoritar e desfavoritar palavras, bem como o acesso à lista de palavras visualizadas. O objetivo é proporcionar uma interface intuitiva e amigável que facilite a interação com o dicionário online.

* Componentes UI incluem:

  * Campos de textos para criar/logar usuário.
  * Botão para cadastrar/logar.
  * Lista de palavras.
  * A palavra é um botão para mostrar mais detalhes.
  * Botão para favoritar/desfavoritar palavras.
  * Botão para reproduzir a fonética da palavra.
  * **Sistema de busca dinâmica** pela palavra.
  * Abas de Palavras, Favoritas e Histórico
  * Sistema de paginação com número máximo de elementos por página e numero de páginas.
  * Botão para visualizar informações do usuário

* Interações com a aplicação:

  * Usuário clica em uma palavra para visualizar mais detalhes.
  * Usuário visualiza uma lista das palavras do dicionário.
  * Usuário pode clicar para favoritar/desfavoritar uma palavra.
  * Usuário pode cadastrar/logar usuário.
  * Usuário pode clicar para visualizar as informações de seu usuário.
  * Usuário pode selecionar por qual página ele quer navegar.
  * Usuário pode clicar para reproduzir a fonética das palavras.
  * Usuário pode buscar por palavras dinamicamente e visualizar a listagem.

* Design

Na idealização e construção do design da aplicação foi utilizada como paleta de cores: 

 * #FF914D
 * #B46636
 * #9e9e9e

## 🌐 API

* A Api é responsável por gerenciar os requests e responses entre o cliente (user's browser) e o banco de dados.

* A Api foi construída para lidar com um proxy de uma API externa e um arquivo de texto com várias palavras baixadas para o banco de dados da API desenvolvida para fazer a listagem.

* Utiliza o **Swagger** para a documentação e teste da Api.

* Utiliza o **Docker** para a conteinerização da Api e do banco de dados.

* Interações com a Api:

  * Recebendo da parte do cliente requisições get, post, ou delete para manipular a lista de palavras.
  * Lidando com as operações correspondentes no banco de dados (e.g., listando palavras, favoritando palavras, desfavoritando palavras, etc), e retornando as respostas proporcionais.

## 🗄️ Banco de Dados

* O banco de dados lista todas as palavras salvas no banco de dados e nao api externa.

* Utilizando um banco de dados não relacional como o MongoDB

* Interações com o Banco de dados:

  * Criando usuário.
  * Histórico de palavras.
  * Palavras favoritadas.
