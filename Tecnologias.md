# IDE

Será utilizada a IDE [IntelXDK](https://software.intel.com/pt-br/intel-xdk) para o desenvolvimento mobile. Ela possui integração com o Apache Cordova.

# Container Mobile
No desenvolvimento da camada de apresentação mobile será utilizado o [Apache Cordova](https://cordova.apache.org/), um _framework_ para desenvolvimento mobile que permite utilizar tecnologias web (HTML, CSS e JavaScript) para desenvolver aplicativos _cross-platform_. Serão geradas versões para Android e iOS.

# Backend

O backend é constituído de uma Restful API.

Na sua construção será utilizado [*Node.js*](https://github.com/agespucrs/susquare/wiki/Node.js), uma linguagem de programação para server-side baseada no V8 (engine javascript de client-side do Chrome), da Google. Node se destaca por ser assíncrona sendo não bloqueador com I/O de dados, além de facilitar a escrita de uma aplicação Web com apenas uma linguagem: JavaScript.

# Sistema de Gerência de Bancos de Dados

Será utilizado o [*MongoDB*](https://www.mongodb.com/) para garantir a persistência dos objetos Json a serem manipulados pelo Node.js. O MongoDB fornece uma solução _schema-based_ para modelar a aplicação de forma simples e direta. Ele inclui validações, ganchos de lógica de negócio, construção de _query_, _built-in_ _type_ _casting_ e mais...

Para integração entre o Node.js e o MongoDB será utilizado o [Moongose] (http://mongoosejs.com/docs/index.html), um ODM/Driver para o MongoDB.

