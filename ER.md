## Project vision.

Uma rede social como um merge de twitter e facebook. Com o objetivo de facilitar a troca de informações com seus amigos, você pode se conectar com outros usuários e trocar todo tipo de informações relevantes que deseja. Juntando seus amigos mais próximos em grupos, você pode se divertir enviando memes e posts engraçados.

## A1: Basics of Social Network

O objetivo principal desse projeto é criação de um programa web semelhante a uma rede social onde um usuário pode interagir usando posts, mensagens diretas ou posts em grupos. Nossa rede social é aberta a todo tipo de pessoa, desde crianças a idosos, porém conhecendo o mercado temos um foco em recolher adolescentes e jovens adultos para fazer parte da nossa plataforma.

Na plataforma temos um utlizador genérico, que inclui o utilizador não registrado e o utilizador registrado. Também possuímos um dono de grupo, membro do grupo e um administrador da plataforma.

O utlizador genérico, ou seja, o utlizador registrado e não registrado conseguem acessar a plataforma contendo a página inicial, com uma opção para fazer login e registro, um link para a página com FAQ, perguntas frequentemente feitas. A página iniciail também possui uma breve descrição da plataforma.

Um usuário não registrado tem acesso a página inicial. Quando se registra é necessario utilizar um email único e criar uma senha para acessar sua conta, depois de registrado deve criar um perfil com seu nome, foto, idade e descrição.

O usuário registrado tendo seu perfil completo, possui uma página pessoal com todas as informações do perfil, todos os seus posts, uma área direcionada aos grupos a que pertence e uma área direcionada a mensagens pessoais que recebe.

Usuários registrados podem procurar outros usuário através de uma barra de pesquisa, na barra pode procurar o nome do perfil e o email do usuário registrado que deseja encontrar. Qualquer usuário registrado pode ver o perfil inicial de outro usuário registrado, contendo nome, foto, descrição e idade, além de um botão de amizade onde outros usuários podem pedi-lo em amizade. Quando um usuário é pedido em amizade recebe uma notificação em sua página pessoal, que podem ser aceita ou não. Apenas quando usuários são amigos os posts, esses podendo ser textos, imagens e vídeos, feitos por cada um podem ser vistos, cada post também vem com a hora e data de quando foram publicados. Usuários podem fazer comentários, de textos apenas, em posts feitos por amigos. Cada usuário registrado possui um feed que contém todas as publicações feitas pelo próprio usuário e por seus amigos, publicações mais recentes aparecem primeiro. Amigos também podem ser enviar mensagem diretas e privadas, essas podendo ser textos, imagens e vídeos.

Qualquer usuário registrado pode criar um grupo, com nome. O usuário que criou o grupo é classificado como dono do grupo, ele pode convidar outros usuários que são seus amigos a fazer parte do grupo, estes recebem uma notificação semelhante a da amizade, tendo de aceitar a solicitção. Uma vez dentro do grupo, podem fazer posts onde somente as pessoas que estão dentro do grupo podem vê-las, também é possível ver a lista de todos os usuários registrados que estão no grupo. O dono do grupo também pode expulsar usuários dentro do grupo, apagar posts feitos pelo grupo e dar permissão de dono do grupo a usuários registrados e pertencentes ao grupo.

O administrador, acessa a plataforma como qualquer usuário e dentro da plataforma tem opções de administrador, além disso ele pode acessar todo o conteúdo dos usuários registrados, incluindo posts e mensagens privadas, pode também deletar usuários registrados, apagar posts e grupos.

---

## A2: Actors and User stories

Este artefato contém a especificação dos atores e suas histórias de usuário, servindo como documentação ágil dos requisitos do projeto.

### 1. Actors

A Social Network possui os atores representados na tabela abaixo.

![Users Diagram](uploads/a0e60a8bef1a1af7e4477b2b325da5f5/Untitled_Diagram.drawio__2_.png)

| Atores | Descrição |
|--------|-----------|
| Usuário genérico | Pode acessar a pagina inicial da plataforma |
| Usuário não registrado | Utilizador que tem interesse na plataforma e gostaria de se juntar a ela, mas ainda nao fez registro |
| Usuário registrado | Utlizador genérico que faz parte da plataforma, faz posts, pode criar amizades, grupos e mandar mensagens |
| Dono do grupo | Criador original do grupo, pode adicionar ou retirar pessoas, deletar posts feitos por usuários e dar permissão de administrador para outros membros |
| Membro do grupo | Pode criar posts |
| Administrador | É o manager da rede social, deve supersionar posts, mensagens e funcionalidades, podendo deleta-los e eliminar usuários. |

### 2. User Stories

Para a rede social temos os determinados tipos de usuários.

**Usuário genérico**
| Identificador | Nome | Prioridade | Descrição |
|------------|------|------------|-----------|
| US01 | Log In | alta | Como um _Usuário Genérico_ eu quero inserir o meu username/email e password para entrar na minha conta pessoal |
| US02 | Sign In | alta | Como um _Usuário Genérico_ eu quero criar uma conta pessoal na rede social para poder usufruir de todas as suas funcionalidades. |
| US03 | Descrição da plataforma | baixa | Como um _Utlizador não Registrado_ eu quero ter acesso a uma pequena descrição da plataforma para perceber melhor como ela funciona|
| US04 | FAQ | baixa |Como um _Utlizador não Registrado_ eu quero ter acesso as perguntas mais frequentes para poder perceber melhor como a plataforma funciona|


**Usuário não registrado**
| Identificador | Nome | Prioridade | Descrição |
|------------|------|------------|-----------|
| US11 | Acesso a plataforma | alta | Como um _Utlizador não Registrado_ eu quero poder ter acesso a página inicial da platforma para poder escolher como proceder a partir de tal|

**Usuário registrado**
| Identificador | Nome | Prioridade | Descrição |
|------------|------|------------|-----------|
| US21 | Pesquisa | alta | Como um _Usuário Registrado_ eu quero pesquisar na barra de pesquisa usando o nome de usuários registrados ou o mail para conseguir encontrar outros perfis de usuários |
| US22 | Pedido de Amizade | alta | Como um _Usuário Registrado_ eu quero enviar um pedido de amizade no perfil de outros usuários para conseguir criar amizades na rede social |
| US23 | Fazer Post | alta | Como um _Usuário Registrado_ eu quero criar um post com conteúdo media (links, vídeos, imagens) para conseguir publicá-lo no meu feed e todos os meus amigos conseguirem ver |
| US24 | Criar um Grupo | alta | Como um _Usuário Registrado_ eu quero criar um grupo de usuários registrados para conseguir fazer posts em grupo |
| US25 | Log out | alta | Como um _Usuário Registrado_ eu quero terminar a minha sessão para poder fazer log in de outras contas e remover as credenciais da sessão |
| US26 | Mandar mensagem para Grupo | alta | Como um _Usuário Registrado_ eu quero mandar mensagens para os grupos a que pertenço para conseguir comunicar com os outros usuários |
| US27 | Feed | alta | Como um _Usuário Registrado_  eu quero ter acesso a um feed de posts para conseguir ver todas as publicações dos meus amigos em ordem da mais recentemente publicada |
| US28 | Editar perfil | média | Como um _Usuário Registrado_ eu quero visualizar e mudar ou deletar as informações do meu perfil (nome, idade, foto, descrição e posts) para conseguir mante-lo atualizado |
| US29 | Comentar Post | media | Como um _Usuário Registrado_ eu quero comentar em forma de texto posts para conseguir responder e opinar sobre os seus conteúdos |


**Dono do grupo**
| Identificador | Nome | Prioridade | Descrição |
|------------|------|------------|-----------|
| US31 | Adicionar pessoas | alta | Como um _Dono do grupo_ eu quero adicionar pessoas ao meu grupo para poder interagir com elas|
| US32 | Remover pessoas | média | Como um _Dono do grupo_ eu quero remover pessoas previamente adicionadas ao meu grupo para que elas não possam mais acessar o grupo|
| US33 | Apagar posts | média | Como um _Dono do grupo_ eu quero apagar posts postados no meu grupo para que não haja posts inadequados dentro do grupo|
| US34 | Gerir donos do grupo | baixa | Como um _Dono do grupo_ eu quero dar permissões de Dono de grupo a outros usuários pertencentes ao meu grupo para que outros usuários possam administrar o grupo também|

**Membro de grupo**
| Identificador | Nome | Prioridade | Descrição |
|------------|------|------------|-----------|
| US41 | Posts | alta | Como _Membro do Grupo_ eu quero poder fazer posts para que todos os outros membros do grupo possam ver |
| US42 | Lista de Membros | média | Como _Membro do Grupo_ eu quero poder ver a lista de todos os membros que estão no grupo para poder saber quem pode ver meus posts |

**Administrador**
| Identificador | Nome | Prioridade | Descrição |
|------------|------|------------|-----------|
| US51 | Log out | alta | Como um _Administrador_ eu quero terminar a minha sessão para poder fazer log in de outras contas ou remover as credenciais da sessão |
| US52 | Remover perfil | alta | Como um _Administrador_ eu quero remover um perfil de um usuário registrado para poder remover contas que quebrem as regras do site, incluíndo postar conteúdo imprório |
| US53 | Remover post | média | Como um _Administrador_ eu quero remover um post de um usuário registrado para poder remover conteúdo impróprio que quebre as regras de conduta do site |
| US54 | Remover grupo | média | Como um _Administrador_ eu quero remover um grupo para poder remover conteúdo impróprio que quebre as regras de conduta do site |

### 3. Requisitos Suplementares
Esta seção contém regras da plataforma, requisitos técnicos a serem seguidos e outros requisitos não funcionais do projeto.

**Regras do negócio**
Uma regra de negócios define ou restringe um aspecto do negócio, com a intenção de afirmar a estrutura do negócio ou influenciar o comportamento do negócio. As regras de negócios geralmente complementam os requisitos de uso ou de interface do usuário.


|Identificador | Nome | Descrição |
|-----------|------|-------------|
| BR01 | Tipos de posts | Os posts na plataforma ou os posts em grupos podem ser apenas de imagens, texto, urls e vídeos, cada posts também possui a hora e data de quando foram publicados |
| BR02 | Tipos de mensagens | As mensagens privadas podem ser apenas de imagens, texto, urls e vídeos |
| BR03 | Registrar | Para se registrar o utlizador génerico precisa ter um email único
| BR04 | Comentar | Um usuário pode comentar posts de seus amigos ou seu próprio posts apenas com texto |
| BR05 | Usuários deletados | Quando um usuário é deletado toda a informação contida no seu perfil é deletada, nome, idade, foto, descrição, posts, entre outros |
| BR06 | Amizades | Quando usuario1 pede usuario2 em amizade eles só viram amigos após usuário2 aceitar a solicitação |
| BR07 | Feed | No meu feed aparece as publicações de todos os meus amigos, aparecendo as mais recentes primeiro |
 

**Requerimentos técnicos**

| Identificador | Nome | Descrição |
|------------|------|-------------|
| **TR01** | **Acessibilidade** | **O sistema deve funcionar 99% do tempo** |
| **TR02** | **Usuabilidade** | **A plataforma deve ser user-friendly, ou seja, fácil de usar** |
| **TR03** | **Escabilidade** | **O sistema deve ser capaz de armazemar todos a informação de usuários registrados e seus posts** |
| TR04 | Acessar páginas | O sistema deve saber identificar o tipo de usuário para mostra-lo a página que ele pode acessar corretamente |
| TR05 | Ética | O sistema deve respeitar a ética, ou seja, não compartilhar informação privada de usuários com outras entidades sem a autorização do próprio usuário |

**Restrições**

| Identificador | Nome | Descrição |
|------------|------|------------|
| C01 | Deadline | A plataforma deve estar a funcionar até o início do mês de fevereiro.|

---

## A3: Information Architecture

Este artefato apresenta uma breve visão geral da arquitetura de informação do sistema a ser desenvolvido. Tem os seguintes objetivos:
1. Ajudar a identificar e descrever os requisitos do usuário;
2. Visualizar e testar empiricamente a interface do usuário da plataforma a ser desenvolvida;
3. Exibir todas as possíveis interações que o usuáio pode ter com a plataforma.

Este artefato inclui dois elementos:
1. Um mapa do site, definindo como as informações são organizadas nas páginas;
2. Um conjunto de wireframes, definindo a funcionalidade e o conteúdo de cada página. Os wireframes são projetados para pelo menos duas das páginas mais importantes.

### 1. Sitemap

A página principal do site será o Home em que qualquer tipo de usuário terá acesso à secção de perguntas frequentes (FAQ) e às informações sobre o site. Também poderão registrar-se aí para depois fazerem Log in e terem acesso ao restos das páginas, incluindo o feed de posts com acesso aos grupos, às mensagens privadas e os perfis de todos os usuários, incluindo o perfil pessoal do usuário que podem editar. Enquanto estiverem no feed qualquer persquisa irá abrir uma nova página e poderão também selecionar um dos posts para carregar uma página só com informações do post. 

#### Figura 1: Social Network sitemap
![Sitemap_3_](uploads/711a5d6d203b6db163ad8cf438fee70f/Sitemap_3_.jpg)



### 2. Wireframes

Nas seguintes figuras estão apresentados os wireframes das páginas do feed (UI02) e do perfil pessoal (UI03) 

#### Figura 2: UI02 - Feed


![UI02](uploads/8b5fa04aa86f5b2aa7bba704d374c1a6/UI02.png)
#### Figura 3: UI03 - Perfil Pessoal

![UI03](uploads/3901e5ef67da541809b86d2238b00452/UI03.png)
---

GROUP 2183, 08/11/2021

* Bianca Mota, up201800169@up.pt  
* Pedro Pereira, up201905508@up.pt
* Paulo Ferreira, up201804977@up.pt
* Francisco Miranda, up201603694@up.pt 
