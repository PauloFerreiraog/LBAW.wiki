## PA: Product and Presentation

## A9: Product

A social network, a merge of Facebook and twitter where you can easily interact with your friends.

### 1. Installation

Link to the release with the final version of the source code: [here](https://git.fe.up.pt/lbaw/lbaw2122/lbaw2183/-/tags/PA)

```
    docker login
    DOCKER_USERNAME=lbaw2183 # Replace by your Docker Hub username
    IMAGE_NAME=lbaw2183     # Replace by your LBAW group name
    ./upload_image.sh
    docker run -it -p 8000:80 -e DB_DATABASE="lbaw2183" -e DB_USERNAME="lbaw2183" -e DB_PASSWORD="postgres" lbaw2183/lbaw2183
    docker run -it lbaw2183/lbaw2183 bash
```

### 2. Usage

http://lbaw2183.lbaw.fe.up.pt

#### 2.1. Administration Credentials


| Username | Password |
|----------|----------|
| admin@example.com | 1234 |

#### 2.2. User Credentials
| Type | Username | Password |
|------|----------|----------|
| basic account and group creator | mario@example.com | 1234 |
| basic account | raquel@example.com | 1234 |
| basic account | andre@example.com | 1234 |


### 3. Application Help

Every page has titles to summarize what is being shown. Also, forms have their own titles and input headers to let the user know what is expected, along with placeholders and an asterisk when field is obrigatory.

Examples:
- [Login](http://lbaw2183.lbaw.fe.up.pt/login)
- [Register](http://lbaw2183.lbaw.fe.up.pt/register)

### 4. Input Validation

We have some input validation implemented, specially on register/login user storie where we check if a new account's password is longer than 6 characters and if the password and confirmation password match.

### 5. Check Accessibility and Usability

Accessibility: [Checklist_de_Acessibilidade_-_SAPO_UX.pdf](uploads/b472137d3ada69075a5184b184bff3b1/Checklist_de_Acessibilidade_-_SAPO_UX.pdf)

Usability: [Checklist_de_Usabilidade_-_SAPO_UX.pdf](uploads/d5bed397632281eb137cde29fd467b5f/Checklist_de_Usabilidade_-_SAPO_UX.pdf)

### 6. CSS Validation

[Resultados_da_validação_CSS_do_W3C_para_app.css__CSS_nível_3_+_SVG_.pdf](uploads/44f6087696f886997d2d36d741021b97/Resultados_da_validação_CSS_do_W3C_para_app.css__CSS_nível_3_+_SVG_.pdf)

### 7. Revisions to the Project

We believe not much has changed from our ER vision. The only projected user storie that we were not able to implement were the notifications.

### 8. Implementation Details

#### 8.1. Libraries Used
 
Font Awesome to use icons for the aplication, [here](https://fontawesome.com)
- [Feed](http://lbaw2183.lbaw.fe.up.pt/feed) - Requires login


#### 8.2 User Stories

| US Identifier | Name | Module | Priority | Team Members | State |
|---------------|------|--------|----------|--------------|-------|
| US01 | Log in | Module A | High/Mandatory |  | 100% |
| US02 | Sign in | Module A | High/Mandatory |  | 100% |
| US11 | FAQ | Module B | Low/Optional |  | 100% |
| US12 | Create post | Module B | High/Mandatory |  | 100% |
| US13 | Feed page | Module B | High/Mandatory |  | 100% |
| US14 | Profile | Module B | Medium/Important | | 100% |
| US21 | Group | Module C | High/Mandatory |  | 100% |
| US22 | Create group | Module C | High/Mandatory | | 100% |
| US31 | Message | Module D | Medium/Important |  | 100% |
| US15 | Comment in post | Module B | Medium/Important |  | 100% |
| US16 | Like in post | Module B | Medium/Important |  | 100% |
| US41 | Add friend | Module E | Medium/Important |  | 100% |
| US03 | Log out | Module A | High/Mandatory | - | 100% |

---

## A10: Presentation

### 1. Product presentation

Our social network is a place where, when logged in, you can meet and interact with your friends.
In here it's possible to message all your friends and write your thoughts and share your images with your friends by uploading them to the site. You can also join and create groups where you can add as many people as you like to talk and share stuff about the group topic. Reacting to your friend's posts is also possible by liking or commenting it.

URL to the product: http://lbaw2183.lbaw.fe.up.pt

### 2. Video presentation

![printvideo](uploads/f2b5801359694c38fde0a80383e0c704/printvideo.png)

https://drive.google.com/file/d/1-cOU6Rq1cO8lCLYEgFwxPG6u5wk2JA9U/view?usp=sharing



GROUP 2183, 21/01/2022

* Bianca Mota, [up201800169@up.pt](mailto:up201800169@up.pt)
* Pedro Pereira, [up201905508@up.pt](mailto:up201905508@up.pt)
* Paulo Ferreira, [up201804977@up.pt](mailto:up201804977@up.pt)
* Francisco Miranda, [up201603694@up.pt](mailto:up201603694@up.pt)