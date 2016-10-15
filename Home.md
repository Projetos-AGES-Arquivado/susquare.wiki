# Bem-vindos à wiki do Vamos Saúde!

<p align="center">
  <img src="https://github.com/agespucrs/susquare-front/blob/master/img/logo-vamosaude-completo-transparente.png?raw=true" alt="Vamos Saúde!" width="30%"/>
</p>

O aplicativo Vamos Saúde! nasceu com o nome de SUSquare (nosso atual codinome) de uma forma bastante singela no primeiro semestre de 2016, na disciplina de Modelagem e Projeto de Banco de Dados do Curso de Bacharelado em Engenharia de Software do Curso de Bacharelado em Engenharia de Software da [FACIN](http://www.pucrs.br/)/[PUCRS](http://www.pucrs.br/).

Ele teve continuidade no segundo semestre de 2016, nas disciplinas de Prática na Agência Experimental II, que tem por objetivo permitir aos alunos vivenciar uma experiência real de desenvolvimento de software, emulando, em alguns aspectos, o ambiente de uma startup.

Além de cumprir os objetivos da disciplina, a motivação para o desenvolvimento do projeto SUSquare foi a possibilidade de aplicar a tecnologia na melhoria de algum processo de gestão pública, criando canais de comunicação diretos entre o cidadão e o governo, permitindo o controle social da atividade pública.

Para isso, a turma concebeu, juntamente com o Observatório Social de Porto Alegre, um aplicativo para auxiliar os cidadãos a ter acesso a postos de saúde, serviços de urgência, hospitais e clínicas, entre outros estabelecimentos de saúde, públicos ou privados, de qualquer município do Brasil. Os cidadãos também podem avaliar a qualidade do atendimento recebido, auxiliando os gestores a melhor seus processos.

## Quem demandou o projeto?

O projeto foi concebido em parceria pelos alunos das disciplinas de Modelagem e Projeto de Banco de Dados (em 2016/1) e Prática na Agência Experimental I e II (em 2016/2) , por meio da [AGES](http://www.ages.pucrs.br/), e pelo [Observatório Social de Porto Alegre](http://portoalegre.osbrasil.org.br).

## Qual o resultado esperado com o desenvolvimento deste projeto?

Além de produzir uma ferramenta útil para sociedade, o projeto permitirá aos alunos trabalhar com o que há de mais moderno em desenvolvimento de software, ou seja, processos e tecnologias atualmente utilizados por empresas de Tecnologia da Informação realmente inovadoras.

Baseada em tecnologia de computação na nuvem, a arquitetura do projeto SUSquare contempla uma API baseada em RESTful services, banco de dados NoSQL, desenvolvimento mobile multi-plataforma com interface responsiva e tecnologia de georreferenciamento.

Além disso, a turma terá um desafio adicional: usar toda sua criatividade para desenvolver um chatbot capaz de “conversar” com o cidadão e saber como ele se sente em relação ao atendimento recebido. O uso de chatbots não chega a ser uma novidade na computação, mas a aplicação de modernas técnicas de inteligência artificial os torna uma forte tendência, já que têm a capacidade de “humanizar” nossa relação com a tecnologia.

## O que o aplicativo fará?

Hmmm... essa pergunta é difícil!

No semestre 2016/1, na disciplina de Modelagem e Projeto de Banco de Dados do Curso de Bacharelado em Engenharia de Software, definimos os [requisitos iniciais](https://github.com/agespucrs/susquare/wiki/Requisitos).

Mas o mundo gira, né??? Então os requisitos estão sempre mudando, evoluindo! É justamente por isso que nosso processo de desenvolvimento adota princípios e técnicas do processo ágil.

Para conferir a quantas andam nossos requisitos, é melhor dar uma olhada na descrição de nossos [épicos e desenho da UX](https://github.com/agespucrs/susquare/wiki/Desenho-da-UX), que foram definidos originalmente em nossa sprint#5.

E veja abaixo nossas principais telas, que surgiram de discussões em nossos brainstorms, foram rabiscadas no quadro branco, evoluíram para mockups e finalmente receberam um tratamento de design.

<style>
/* Style the Image Used to Trigger the Modal */
#myImg {
    border-radius: 5px;
    cursor: pointer;
    transition: 0.3s;
}
#myImg:hover {opacity: 0.7;}
/* The Modal (background) */
.modal {
    display: none; /* Hidden by default */
    position: fixed; /* Stay in place */
    z-index: 1; /* Sit on top */
    padding-top: 100px; /* Location of the box */
    left: 0;
    top: 0;
    width: 100%; /* Full width */
    height: 100%; /* Full height */
    overflow: auto; /* Enable scroll if needed */
    background-color: rgb(0,0,0); /* Fallback color */
    background-color: rgba(0,0,0,0.9); /* Black w/ opacity */
}
/* Modal Content (Image) */
.modal-content {
    margin: auto;
    display: block;
    width: 80%;
    max-width: 700px;
}
/* Caption of Modal Image (Image Text) - Same Width as the Image */
#caption {
    margin: auto;
    display: block;
    width: 80%;
    max-width: 700px;
    text-align: center;
    color: #ccc;
    padding: 10px 0;
    height: 150px;
}
/* Add Animation - Zoom in the Modal */
.modal-content, #caption { 
    -webkit-animation-name: zoom;
    -webkit-animation-duration: 0.6s;
    animation-name: zoom;
    animation-duration: 0.6s;
}
@-webkit-keyframes zoom {
    from {-webkit-transform:scale(0)} 
    to {-webkit-transform:scale(1)}
}
@keyframes zoom {
    from {transform:scale(0)} 
    to {transform:scale(1)}
}
/* The Close Button */
.close {
    position: absolute;
    top: 15px;
    right: 35px;
    color: #f1f1f1;
    font-size: 40px;
    font-weight: bold;
    transition: 0.3s;
}
.close:hover,
.close:focus {
    color: #bbb;
    text-decoration: none;
    cursor: pointer;
}
/* 100% Image Width on Smaller Screens */
@media only screen and (max-width: 700px){
    .modal-content {
        width: 100%;
    }
}
</style>
<script type='text/javascript'>
// Get the modal
var modal = document.getElementById('myModal');
// Get the image and insert it inside the modal - use its "alt" text as a caption
var img = document.getElementById('myImg');
var modalImg = document.getElementById("img01");
var captionText = document.getElementById("caption");
img.onclick = function(){
    modal.style.display = "block";
    modalImg.src = this.src;
    captionText.innerHTML = this.alt;
}
// Get the <span> element that closes the modal
var span = document.getElementsByClassName("close")[0];
// When the user clicks on <span> (x), close the modal
span.onclick = function() { 
  modal.style.display = "none";
}
</script>
<p align="center">
<img id="myImg01" src="https://github.com/agespucrs/susquare-front/blob/master/ux/pages/loader.png" alt="Loader" width=300" height="200"><div id="myModal" class="modal"><span class="close" onclick="document.getElementById('myModal').style.display='none'">&times;</span><img class="modal-content" id="img01"><div id="caption"></div></div>
<img id="myImg02" src="https://github.com/agespucrs/susquare-front/blob/master/ux/pages/registrar-usuario-01.png" alt="Registrar usuário 1" width=300" height="200"><div id="myModal" class="modal"><span class="close" onclick="document.getElementById('myModal').style.display='none'">&times;</span><img class="modal-content" id="img02"><div id="caption"></div></div>
<img id="myImg03" src="https://github.com/agespucrs/susquare-front/blob/master/ux/pages/registrar-usuario-02.png" alt="Registrar usuário 2" width=300" height="200"><div id="myModal" class="modal"><span class="close" onclick="document.getElementById('myModal').style.display='none'">&times;</span><img class="modal-content" id="img03"><div id="caption"></div></div>
<img id="myImg04" src="https://github.com/agespucrs/susquare-front/blob/master/ux/pages/localizar-estabelecimento-01.png" alt="Localizar estabelecimento 1" width=300" height="200"><div id="myModal" class="modal"><span class="close" onclick="document.getElementById('myModal').style.display='none'">&times;</span><img class="modal-content" id="img04"><div id="caption"></div></div>
<img id="myImg05" src="https://github.com/agespucrs/susquare-front/blob/master/ux/pages/localizar-estabelecimento-02.png" alt="Localizar estabelecimento 2" width=300" height="200"><div id="myModal" class="modal"><span class="close" onclick="document.getElementById('myModal').style.display='none'">&times;</span><img class="modal-content" id="img05"><div id="caption"></div></div>
<img id="myImg06" src="https://github.com/agespucrs/susquare-front/blob/master/ux/pages/localizar-estabelecimento-03.png" alt="Localizar estabelecimento 3" width=300" height="200"><div id="myModal" class="modal"><span class="close" onclick="document.getElementById('myModal').style.display='none'">&times;</span><img class="modal-content" id="img06"><div id="caption"></div></div>
<img id="myImg07" src="https://github.com/agespucrs/susquare-front/blob/master/ux/pages/atendimento-01.png" alt="Registrar atendimento 1" width=300" height="200"><div id="myModal" class="modal"><span class="close" onclick="document.getElementById('myModal').style.display='none'">&times;</span><img class="modal-content" id="img07"><div id="caption"></div></div>
<img id="myImg08" src="https://github.com/agespucrs/susquare-front/blob/master/ux/pages/atendimento-02.png" alt="Registrar atendimento 2" width=300" height="200"><div id="myModal" class="modal"><span class="close" onclick="document.getElementById('myModal').style.display='none'">&times;</span><img class="modal-content" id="img08"><div id="caption"></div></div>
<img id="myImg09" src="https://github.com/agespucrs/susquare-front/blob/master/ux/pages/atendimento-03.png" alt="Registrar atendimento 3" width=300" height="200"><div id="myModal" class="modal"><span class="close" onclick="document.getElementById('myModal').style.display='none'">&times;</span><img class="modal-content" id="img09"><div id="caption"></div></div>
<img id="myImg10" src="https://github.com/agespucrs/susquare-front/blob/master/ux/pages/atendimento-04.png" alt="Registrar atendimento 4" width=300" height="200"><div id="myModal" class="modal"><span class="close" onclick="document.getElementById('myModal').style.display='none'">&times;</span><img class="modal-content" id="img10"><div id="caption"></div></div>
<img id="myImg11" src="https://github.com/agespucrs/susquare-front/blob/master/ux/pages/feedback-01.png" alt="Registrar feedback 1" width=300" height="200"><div id="myModal" class="modal"><span class="close" onclick="document.getElementById('myModal').style.display='none'">&times;</span><img class="modal-content" id="img11"><div id="caption"></div></div>
<img id="myImg12" src="https://github.com/agespucrs/susquare-front/blob/master/ux/pages/feedback-02.png" alt="Registrar feedback 2" width=300" height="200"><div id="myModal" class="modal"><span class="close" onclick="document.getElementById('myModal').style.display='none'">&times;</span><img class="modal-content" id="img12"><div id="caption"></div></div>
<img id="myImg13" src="https://github.com/agespucrs/susquare-front/blob/master/ux/pages/checkout-01.png" alt="Registrar checkout 1" width=300" height="200"><div id="myModal" class="modal"><span class="close" onclick="document.getElementById('myModal').style.display='none'">&times;</span><img class="modal-content" id="img13"><div id="caption"></div></div>
<img id="myImg14" src="https://github.com/agespucrs/susquare-front/blob/master/ux/pages/checkout-02.png" alt="Registrar checkout 2" width=300" height="200"><div id="myModal" class="modal"><span class="close" onclick="document.getElementById('myModal').style.display='none'">&times;</span><img class="modal-content" id="img14"><div id="caption"></div></div>
<img id="myImg15" src="https://github.com/agespucrs/susquare-front/blob/master/ux/pages/avaliar-01.png" alt="Avaliar atendimento 1" width=300" height="200"><div id="myModal" class="modal"><span class="close" onclick="document.getElementById('myModal').style.display='none'">&times;</span><img class="modal-content" id="img15"><div id="caption"></div></div>
<img id="myImg16" src="https://github.com/agespucrs/susquare-front/blob/master/ux/pages/avaliar-02.png" alt="Avaliar atendimento 2" width=300" height="200"><div id="myModal" class="modal"><span class="close" onclick="document.getElementById('myModal').style.display='none'">&times;</span><img class="modal-content" id="img16"><div id="caption"></div></div>
<img id="myImg17" src="https://github.com/agespucrs/susquare-front/blob/master/ux/pages/avaliar-03.png" alt="Avaliar atendimento 3" width=300" height="200"><div id="myModal" class="modal"><span class="close" onclick="document.getElementById('myModal').style.display='none'">&times;</span><img class="modal-content" id="img17"><div id="caption"></div></div>
<img id="myImg18" src="https://github.com/agespucrs/susquare-front/blob/master/ux/pages/about-01.png" alt="About 1" width=300" height="200"><div id="myModal" class="modal"><span class="close" onclick="document.getElementById('myModal').style.display='none'">&times;</span><img class="modal-content" id="img18"><div id="caption"></div></div>
<img id="myImg19" src="https://github.com/agespucrs/susquare-front/blob/master/ux/pages/about-02.png" alt="About 2" width=300" height="200"><div id="myModal" class="modal"><span class="close" onclick="document.getElementById('myModal').style.display='none'">&times;</span><img class="modal-content" id="img19"><div id="caption"></div></div>
<img id="myImg20" src="https://github.com/agespucrs/susquare-front/blob/master/ux/pages/about-03.png" alt="About 3" width=300" height="200"><div id="myModal" class="modal"><span class="close" onclick="document.getElementById('myModal').style.display='none'">&times;</span><img class="modal-content" id="img20"><div id="caption"></div></div>
<img id="myImg21" src="https://github.com/agespucrs/susquare-front/blob/master/ux/pages/about-04.png" alt="About 4" width=300" height="200"><div id="myModal" class="modal"><span class="close" onclick="document.getElementById('myModal').style.display='none'">&times;</span><img class="modal-content" id="img21"><div id="caption"></div></div>
<img id="myImg22" src="https://github.com/agespucrs/susquare-front/blob/master/ux/pages/about-05.png" alt="About 5" width=300" height="200"><div id="myModal" class="modal"><span class="close" onclick="document.getElementById('myModal').style.display='none'">&times;</span><img class="modal-content" id="img22"><div id="caption"></div></div>
<img id="myImg23" src="https://github.com/agespucrs/susquare-front/blob/master/ux/pages/about-06.png" alt="About 6" width=300" height="200"><div id="myModal" class="modal"><span class="close" onclick="document.getElementById('myModal').style.display='none'">&times;</span><img class="modal-content" id="img23"><div id="caption"></div></div>
<img id="myImg24" src="https://github.com/agespucrs/susquare-front/blob/master/ux/pages/about-07.png" alt="About 7" width=300" height="200"><div id="myModal" class="modal"><span class="close" onclick="document.getElementById('myModal').style.display='none'">&times;</span><img class="modal-content" id="img24"><div id="caption"></div></div>
</p>

Na nossa Sprint#5 detalhamos [épicos](https://github.com/agespucrs/susquare/wiki/Desenho-da-UX) a partir da análise e projeto da UX.

# Entenda como estamos tocando o projeto

Entenda um pouco mais o nosso [processo de desenvolvimento](https://github.com/agespucrs/susquare/wiki/Processo-de-Desenvolvimento) de software.

Embora as tarefas do nosso cronograma mudem bastante, já que reagimos MUITO rapidamente à mudança, temos um deadline bem definido: 02/12/2016!!! Veja nosso [cronograma de projeto](https://github.com/agespucrs/susquare/wiki/Cronograma-do-projeto).

E acompanhe nosso progresso:
- [Waffle](https://waffle.io/agespucrs/susquare): o nosso scrum board (somos 100% digitais!!!)
- [GitHub](https://github.com/agespucrs/susquare/): o hospedeiro do nosso repositório (dã).

Vamos ~~tentar~~ seguir o [successful-git-branching-model](http://nvie.com/posts/a-successful-git-branching-model/) para o git. Esse [link](https://gist.github.com/jbenet/ee6c9ac48068889b0912) mostra um pouco mais sobre esse modelo. Qualquer dúvida sobre isso contatar, os mitos Marcus Kuquert ou Gabriel Machado.

E nossa comunicação acontece via:
- [Slack](https://susquare.slack.com/messages): um cliente de chat multiplataforma integrado com o GitHub.

# Meetings

Nossas meetings estão registradas [aqui](https://github.com/agespucrs/susquare/wiki/Meetings).

# Tecnologias que estamos usando

## IDE

Será utilizada a IDE [Intel XDK](https://github.com/agespucrs/susquare/wiki/Intel-XDK) para o desenvolvimento mobile. Ela possui integração com o Apache Cordova.

## Container Mobile

No desenvolvimento da camada de apresentação mobile será utilizado o [Apache Cordova](https://github.com/agespucrs/susquare/wiki/Apache-Cordova), um _framework_ para desenvolvimento mobile que permite utilizar tecnologias web (HTML, CSS e JavaScript) para desenvolver aplicativos _cross-platform_. Serão geradas versões para Android e iOS.

## Backend

O backend é constituído de uma [RESTful API](http://adrianmejia.com/blog/2014/10/01/creating-a-restful-api-tutorial-with-nodejs-and-mongodb/) construída com o [Node.js](https://github.com/agespucrs/susquare/wiki/Node.js).

## Sistema de Gerência de Bancos de Dados

Será utilizado o [MongoDB](https://github.com/agespucrs/susquare/wiki/Mongo-DB) para garantir a persistência dos objetos JSON a serem manipulados pelo Node.js. O MongoDB fornece uma solução _schema-based_ para modelar a aplicação de forma simples e direta. Ele inclui validações, ganchos de lógica de negócio, construção de _query_, _built-in_ _type_ _casting_ e mais...
