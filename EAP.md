# EAP: Architecture Specification and Prototype

> Uma rede social como um merge de twitter e facebook. Com o objetivo de facilitar a troca de informações com seus amigos, você pode se conectar com outros usuários e trocar todo tipo de informações relevantes que deseja. Juntando seus amigos mais próximos em grupos, você pode se divertir enviando memes e posts engraçados.

## A7: Web Resources Specification

### 1. Overview

> Identify and overview the modules that will be part of the application. 

| Name | Description |
| ------ | ------ |
| **M01: Authentication and Individual Profile**  | Web resources associated with user authentication and individual profile management. Includes the following system features: login/logout, registration, credential recovery, view and edit personal profile information.  |
| **M02: Messages** | Web resources associated with messages. Includes send message, view messages(..) 
| **M03: Notifications** | Web resources associated with notifications. Includes view notifications, open notifications
| **M04: Administrator** | Web resources associated with administrator actions. Includes banning user,...
| **M05: Posts** | Web resources associated with posts. Includes creating, posting and deleting posts.
| **M06: Comments** | Web resources associated with comments. Includes creating, posting and deleting comments.
| **M07: Static Pages** | Web resources associated with static pages


### 2. Permissions

> Define the permissions used by each module, necessary to access its data and features.  

|  | header | Description |
| ------ | ------ | ------ |
| **PUB** | Public | Users without privileges  |
| **USR** | User | Authenticated users  |
| **OWN** | Owner | User that are owners of the information (e.g. own profile, own items) |
| **ADM** | Administrator | System administrators  |


### 3. OpenAPI Specification

OpenAPI specification in YAML format to describe the web application's web resources.

Link to the `a7_openapi.yaml` file in the group's repository.


```yaml
openapi: 3.0.0

info:
 version: '1.0'
 title: 'LBAW Social Network API'
 description: 'Web Resources Specification (A7) for SocialNetwork'

servers:
- url: http://lbaw.fe.up.pt
 description: Production server

externalDocs:
 description: Find more info here.
 url: https://git.fe.up.pt/lbaw/lbaw2122/lbaw2183/-/wikis/EAP

tags:
 - name: 'M01: Authentication and Individual Profile'
 - name: 'M02: Messages'
 - name: 'M03: Notifications'
 - name: 'M04: Administrator'
 - name: 'M05: Posts'
 - name: 'M06: Comments'
 - name: 'M07: Static Pages'

paths:
 /login:
   get:
     operationId: R101
     summary: 'R101: Login Form'
     description: 'Provide login form. Access: PUB'
     tags:
       - 'M01: Authentication and Individual Profile'
     responses:
       '200':
         description: 'Ok. Show Log-in UI'
   post:
     operationId: R102
     summary: 'R102: Login Action'
     description: 'Processes the login form submission. Access: PUB'
     tags:
       - 'M01: Authentication and Individual Profile'

     requestBody:
       required: true
       content:
         application/x-www-form-urlencoded:
           schema:
             type: object
             properties:
               email:          # <!--- form field name
                 type: string
               password:    # <!--- form field name
                 type: string
             required:
              - email
              - password

     responses:
       '302':
         description: 'Redirect after processing the login credentials. Access: USR,ADM'
         headers:
           Location:
             schema:
               type: string
             examples:
               302Success:
                 description: 'Successful authentication. Redirect to user profile.'
                 value: '/users/{id}'
               302Error:
                 description: 'Failed authentication. Redirect to login form.'
                 value: '/login'

 /logout:

   post:
     operationId: R103
     summary: 'R103: Logout Action'
     description: 'Logout the current authenticated user. Access: USR, ADM'
     tags:
       - 'M01: Authentication and Individual Profile'
     responses:
       '302':
         description: 'Redirect after processing logout.'
         headers:
           Location:
             schema:
               type: string
             examples:
               302Success:
                 description: 'Successful logout. Redirect to login form.'
                 value: '/login'

 /register:
   get:
     operationId: R104
     summary: 'R104: Register Form'
     description: 'Provide new user registration form. Access: PUB'
     tags:
       - 'M01: Authentication and Individual Profile'
     responses:
       '200':
         description: 'Ok. Show Sign-Up UI'

   post:
     operationId: R105
     summary: 'R105: Register Action'
     description: 'Processes the new user registration form submission. Access: PUB'
     tags:
       - 'M01: Authentication and Individual Profile'

     requestBody:
       required: true
       content:
         application/x-www-form-urlencoded:
           schema:
             type: object
             properties:
               name:
                 type: string
               email:
                 type: string
               picture:
                 type: string
                 format: binary
             required:
                                    - email
                                   - password

     responses:
       '302':
         description: 'Redirect after processing the new user information.'
         headers:
           Location:
             schema:
               type: string
             examples:
               302Success:
                 description: 'Successful authentication. Redirect to user profile.'
                 value: '/users/{id}'
               302Failure:
                 description: 'Failed authentication. Redirect to login form.'
                 value: '/login'

## Individual Profile ##

 /users/{id}:
   get:
     operationId: R106
     summary: 'R106: View user profile. Access: USR,ADM'
     description: 'Show the individual user profile. Access: USR'
     tags:
       - 'M01: Authentication and Individual Profile'

     parameters:
       - in: path
         name: id
         schema:
           type: integer
         required: true

     responses:
       '200':
         description: 'Ok. Show User Profile UI'

## M02 Messages (send messages, view_messages) ##

/messages

    get:
      operationId: R201
      summary: "R201: View Messages"
      description: "View a users personal messages. Access: OWN"
      tags:
        - "M02: Messages"
      parameters:
        - name: id
          in: query
          description: Primary key of a user.
          required: false
          schema:
            type: integer
      responses:
        "200":
          description: "Ok. Show messages"
        "400":
          description: "Error. Bad request."
        "401":
          description: "Error. Unauthorized."
        "403":
          description: "Error. Forbidden."
        "404":
          description: "Error. Not found."

/message/{id}

    post:
      operationId: R202
      summary: "R202: Send Message"
      description: "Send a message to a user. Access: USR,ADM"
      tags:
        - "M02: Messages"
      parameters:
        - name: id
          in: query
          description: Primary key of receiver.
          required: false
          schema:
            type: integer
      responses:
        "200":
          description: "Ok. Message sent"
        "400":
          description: "Error. Bad request."
        "401":
          description: "Error. Unauthorized."
        "403":
          description: "Error. Forbidden you need to be friend with user."
        "404":
          description: "Error. Not found."






 
## M03: Notifications (view notifications, open notification) ##

/notifications

    get:
      operationId: R301
      summary: "R301: View notifications of a user"
      description: "View a user's notifications. Access:OWN,ADM"
      tags:
        - "M03: Notifications"
      parameters:
        - name: id
          in: query
          description: Primary key of user.
          required: false
          schema:
            type: integer
      responses:
        "200":
          description: "Ok. Show notifications"
        "400":
          description: "Error. Bad request."
        "401":
          description: "Error. Unauthorized."
        "403":
          description: "Error. Forbidden."
        "404":
          description: "Error. Not found."


??

##M04: Administrator##

/ban

post:
      operationId: R401
      summary: "R4021: Ban user"
      description: "Ban a user. Access: ADM"
      tags:
        - "M04: Administrator"
      parameters:
        - name: id
          in: query
          description: Primary key of user that we want to be banned.
          required: false
          schema:
            type: integer
      responses:
        "200":
          description: "Ok. User banned."
          content:
            application/json:
              schema:
                type: object
                properties:
                  name:
                    type: string
                    description: The banned user name.
        "400":
          description: "Error. Bad request."
        "401":
          description: "Error. Unauthorized."
        "403":
          description: "Error. Forbidden."
        "404":
          description: "Error. Not found."

/ban_post

post:
      operationId: R402
      summary: "R402: Ban user"
      description: "Ban a user. Access: ADM"
      tags:
        - "M04: Administrator"
      parameters:
        - name: id
          in: query
          description: Primary key of post that we want banned.
          required: false
          schema:
            type: integer
      responses:
        "200":
          description: "Ok. User banned."
        
        "400":
          description: "Error. Bad request."
        "401":
          description: "Error. Unauthorized."
        "403":
          description: "Error. Forbidden."
        "404":
          description: "Error. Not found."
(deleter comentarios??)

##M05 Posts ##

/post/create(??)
post:
      operationId: R501
      summary: "R501: Post a post"
      description: "Post a post. Access:USR,ADM"
      tags:
        - "M05: Posts"
      parameters:
        - name: text
          description: text content of post
          required: true
          in: query
          schema:
            type: string
      responses:
        "200":
          description: "Success. Post Successful."
        "400":
          description: "Error. Bad request."
        "401":
          description: "Error. Unauthorized."
        "403":
          description: "Error. Forbidden."

/post/{id}/edit
 put:
      operationId: R502
      summary: "R502: Edit a post"
      description: "Edit a post. Access: OWN"
      tags:
        - "M05: Posts"
      parameters:
        - name: id
          description: Primary key of post
          required: true
          in: path
          schema:
            type: integer
        - name: content
          in: query
          description: New main content of the question
          required: true
          schema:
            type: string
      responses:
        "200":
          description: "Ok. Successfuly edited post."
        "400":
          description: "Error. Bad request."
        "401":
          description: "Error. Unauthorized."
        "403":
          description: "Error. Forbidden."
        "404":
          description: "Error. Not found."
        "500":
          description: "Error. Internal server error."

post/{id}/delete:
    delete:
      operationId: R503
      summary: "R503: Delete post"
      description: "Delete post. Access: MOD, OWN"
      tags:
        - "M05: Posts"
      parameters:
        - in: path
          name: id
          description: Question's content id
          schema:
            type: integer
          required: true
      responses:
        "200":
          description: "Ok. Question deleted."
        "400":
          description: "Error. Bad request."
        "401":
          description: "Error. Unauthorized."
        "403":
          description: "Error. Forbidden."
        "404":
          description: "Error. Not found."



##M06: Comments ##

comment/insert:
    post:
      operationId: R601
      summary: "R601: Insert a comment in a post"
      description: "Insert a comment t in a post. Access: USR,ADM"
      tags:
        - "M06: Comments"
      parameters:
        - name: post_id
          in: query
          description: Primary key of the post that will be commented.
          required: true
          schema:
            type: integer
        - name: content
          in: query
          description: text content of the comment
          required: true
          schema:
            type: string
      responses:
        "201":
          description: "Success. Inserted comment."
        "400":
          description: "Error. Bad request."
        "401":
          description: "Error. Unauthorized."
        "403":
          description: "Error. Forbidden."
        "404":
          description: "Error. Not found."
    
comment/{id}/edit:
    put:
      operationId: R502
      summary: "R502: Edit a comment"
      description: "Edit a comment. Access: OWN"
      tags:
        - "M05: Comment"
      parameters:
        - name: id
          description: Primary key of the comment
          required: true
          in: path
          schema:
            type: integer
        - name: content
          in: query
          description: New content of the comment
          required: true
          schema:
            type: string
      responses:
        "200":
          description: "Ok. Successfuly edited comment."
        "400":
          description: "Error. Bad request."
        "401":
          description: "Error. Unauthorized."
        "403":
          description: "Error. Forbidden."
        "404":
          description: "Error. Not found."
        "500":
          description: "Error. Internal server error."

comment/{id}/delete:
    delete:
      operationId: R503
      summary: "R503: Delete a comment"
      description: "Delete comment. Access: MOD, OWN"
      tags:
        - "M05: Delete comment"
      parameters:
        - in: path
          name: id
          description: Comment's id
          schema:
            type: integer
          required: true
      responses:
        "200":
          description: "Ok. Comment deleted."
        "400":
          description: "Error. Bad request."
        "401":
          description: "Error. Unauthorized."
        "403":
          description: "Error. Forbidden."
        "404":
          description: "Error. Not found."



##M07: Static Pages ##

/about:
    get:
      operationId: R701
      summary: "R701: About page"
      description: "Show about page. Access: PUB"
      tags:
        - "M07: Static Pages"
      responses:
        "200":
          description: "Ok. Show (href of about page)"

  /faq:
    get:
      operationId: R702
      summary: "R602: FAQ Page"
      description: "Show FAQ page. Access: PUB"
      tags:
        - "M07: Static Pages"
      responses:
        "200":
          description: "Ok. Show (faq page)"




```

---


## A8: Vertical prototype

> Brief presentation of the artefact goals.

### 1. Implemented Features

#### 1.1. Implemented User Stories

> Identify the user stories that were implemented in the prototype.  

| User Story reference | Name                   | Priority                   | Description                   |
| -------------------- | ---------------------- | -------------------------- | ----------------------------- |
| US01                 | Log in | Alta | Como um *Usuário Genérico* eu quero inserir o meu username/email e password para entrar na minha conta pessoal |
| US02                 | Sign In | Alta | Como um *Usuário Genérico* eu quero criar uma conta pessoal na rede social para poder usufruir de todas as suas funcionalidades. |
| US03                 | Descrição da plataforma | baixa | Como um *Utlizador não Registrado* eu quero ter acesso a uma pequena descrição da plataforma para perceber melhor como ela funciona |
| US04                 | FAQ | baixa | Como um *Utlizador não Registrado* eu quero ter acesso as perguntas mais frequentes para poder perceber melhor como a plataforma funciona |
| US11                 | Acesso a plataforma | alta | Como um *Utlizador não Registrado* eu quero poder ter acesso a página inicial da platforma para poder escolher como proceder a partir de tal |
| US25                 | Log out | alta | Como um *Usuário Registrado* eu quero terminar a minha sessão para poder fazer log in de outras contas e remover as credenciais da sessão |

#### 1.2. Implemented Web Resources

> Identify the web resources that were implemented in the prototype.  

Module M01: Public

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R200: Show Welcome Page | [/](http://lbaw2183.lbaw.fe.up.pt/) |
| R201: Show About Us Page | [/about_us](http://lbaw2183.lbaw.fe.up.pt//about_us) |
| R202: Show FAQ Page | [/faq](http://lbaw2183.lbaw.fe.up.pt//faq) |


Module M02: Authentication and Individual Profile

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R300: Login Form | [/login](http://lbaw2183.lbaw.fe.up.pt/login) |
| R301: Login Action | POST /login |
| R302: Logout Action | POST /login |
| R303: Register Form | [/register](http://lbaw2183.lbaw.fe.up.pt//register)
| R304: Register Action | POST /register |

### 2. Prototype

[Still not Working Prototype](http://lbaw2183.lbaw.fe.up.pt//)(Must be inside FEUP network(VPN))  

user: admin@example.com  
password: 1234


## Revision history

Changes made to the first submission:
1. Nothing yet

***
GROUP 2183, 04/2/2021

* Bianca Mota, up201800169@up.pt  
* Pedro Pereira, up201905508@up.pt
* Paulo Ferreira, up201804977@up.pt
* Francisco Miranda, up201603694@up.pt (editor)