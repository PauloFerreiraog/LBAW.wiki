## A4: Conceptual Data Model

4.1 Class Diagram

The UML diagram in Figure 1 presents the main organisational entities, the relationships between them, attributes and their domains, and the multiplicity of relationships for the **Social Network** platform.

![UML_Social_Network](uploads/e8881996f81b334ef2e313841ddc927f/UML_Social_Network.jpg)

4.2 Additional Business Rules

## A5:Relational Schema, validation and schema refinement

**5.1 Relational Schema**

| Relation Reference | Relation Compact Notation | 
|------------|------|
| R01 | user(<ins>user_id</ins>,name **NN**,email **U**,password **NN**,birthday,biography,image,isAdmin **NN**) |
| R02 | message(<ins>message_id</ins>,sender_id → user **NN**, receiver_id → user **NN**,date **NN**,text **NN**,read **NN**) | 
| R03 | group(<ins>group_id</ins,name **NN**,<ins>creator_id -> user </ins>, members_count >0, date **NN**) | 
| R04 | friendship(<ins>friendship_id</ins>,sender_id -> user, receiver_id ->user ,date **NN**,accepted **NN**) |
| R05 | post(<ins>post_id</ins>, group_id->group, creator_id->user **NN**,reporter_id->user,description **NN**, date **NN**, imagem, likes **NN** likes>=0)|
| R06 | comment(<ins>comment_id</ins>,creator_id->user,reporter_id->user,comment **NN**, date)
| R07 | notifications(<ins>notification_id</ins>,receiver_id -> user ,date)
| R08 | notification_friendship(<ins>notification_id</ins>,friendship_id->friendship **NN**)
| R09 | notification_comment(<ins>notification_id</ins>,comment_id->comment **NN**)
| R10 | notification_message(<ins>notification_id</ins>,message_id->message **NN**)
|R11|comment_in_post(<ins>id_comment</ins> → comment, <ins>id_post</ins> → post NN)
| R12 | group_user(<ins>user_id</ins> → user, <ins>group_id</ins> → group)

**5.2 Domains**
Specification of additional domains:

**5.3 Schema Validation**

_To validate the Relational Schema obtained from the Conceptual Data Model, all functional dependencies are identified and the normalization of all relation schemas is accomplished._

| **Table R01** | user | 
|------------|------|
| **Keys**|{user_id},{email}|
| **Functional Dependencies**|------|
| FD0101 | {user_id} -> {name,email,password,birthday,biography,isAdmin,image)  |
| **Normal Form** | BCNF |



| **Table R02** | message | 
|------------|------|
| **Keys**|{message_id}|
| **Functional Dependencies**|------|
| FD0201 | {message_id}-> ->{receiver_id,sender_id,date,text,read} |
| **Normal Form** | BCNF |

| **Table R03** | group |
|------------|------| 
| **Keys**|{group_id},{owner_id}|
| **Functional Dependencies**|{group_id}->{owner_id,members_count,date}|
| FD0301 |  |
| **Normal Form** | BCNF |

| **Table R04** | friendship | 
|------------|------|
| **Keys**|{friendship_id}|
| **Functional Dependencies**|------|
| FD0401 | {friendship_id}->{date,accepted,sender_id,receiver_id} |
| **Normal Form** | BCNF |


| **Table R05** | post |
|------------|------| 
| **Keys**|{post_id}|
| **Functional Dependencies**|------|
| FD0501 |{post_id}->{group_id,creator_id,description,date,imagem,likes}  |
| **Normal Form** | BCNF |

| **Table R06** | comment |
|------------|------| 
| **Keys**|{comment_id}|
| **Functional Dependencies**|------|
| FD0601 | {comment_id}->{creator_id,reporter_id,comment,date} |
| **Normal Form** | BCNF |

| **Table R07** | notifications | 
|------------|------|
| **Keys**|{notifications_id}|
| **Functional Dependencies**|------|
| FD0701 | {notifications_id}->{receiver_id,date}|
| **Normal Form** | BCNF |

| **Table R08** | notification_friendship | 
|------------|------|
| **Keys**|{notifications_id,friendship_id}|
| **Functional Dependencies**|------|
| FD0801 | |
| **Normal Form** | BCNF |

| **Table R09** | notification_comment | 
|------------|------|
| **Keys**|{notifications_id,comment_id}|
| **Functional Dependencies**|------|
| FD0901 ||
| **Normal Form** | BCNF |

| **Table R10** | notification_message | 
|------------|------|
| **Keys**|{notifications_id,message_id}|
| **Functional Dependencies**|------|
| FD1001 | |
| **Normal Form** | BCNF |

| **Table R11** | comment_in_post | 
|------------|------|
| **Keys**|{id_comment,id_post}|
| **Functional Dependencies**|------|
| FD1101 | |
| **Normal Form** | BCNF |


| **Table R12** | group_user | 
|------------|------|
| **Keys**|{user_id,group_id}|
| **Functional Dependencies**|------|
| FD1201 | |
| **Normal Form** | BCNF |

**A6: Indexes, triggers, transactions and database population**

**1.Database Workload**

| **Relation** | Relation name | Order of magnitude | Estimated Growth |
| ------ | ------ | ------ | ------|
| R01 | user | 10 k  | 10 |
| R02 | message | 100 k  | 1 k |
| R03 | group | 1 k  | 10 |
| R04 | friendship | 1 k  | 10 |
| R05 | post | 10 k  | 100 |
| R06 | comment | 100 k  | 100 |
| R07 | notifications | 100 k  | 1 k |
| R08 | notification_friendship | 1 k  | 100 |
| R09 | notification_comment | 1 k  | 100 |
| R10 | notification_message | 1 k  | 100 |
| R11 | comment_in_post | 100 k  | 100 |
| R12 | group_user | 10 k  | 100 |



## Annex A. SQL Code


**A.1 Database Schema**

DROP TYPE IF EXISTS state CASCADE;
CREATE TYPE state AS ENUM ('pending', 'accepted', 'rejected');

-----------------------------------------
-- TABLES
-----------------------------------------
DROP TABLE IF EXISTS users CASCADE;
CREATE TABLE users(
    id SERIAL NOT NULL,
    name TEXT NOT NULL,
    email TEXT NOT NULL,
    password TEXT NOT NULL,
    birthday DATE,
    image TEXT DEFAULT 'img/user_pic.png',
    isAdmin BOOLEAN NOT NULL,
    remember_token VARCHAR,
    CONSTRAINT user_pkey PRIMARY KEY (id),
    CONSTRAINT email_unique UNIQUE (email)
);

DROP TABLE IF EXISTS "group" CASCADE;
CREATE TABLE "group"(
    id SERIAL NOT NULL,
    name TEXT NOT NULL,
    photo text,
    creator_id integer NOT NULL,
    CONSTRAINT group_pkey PRIMARY KEY (id),
    CONSTRAINT creator_fkey FOREIGN KEY (creator_id)
        REFERENCES users (id) 
        ON UPDATE CASCADE
        ON DELETE CASCADE
);

DROP TABLE IF EXISTS group_member CASCADE;
CREATE TABLE group_member
(   
    id serial NOT NULL ,
    group_id integer NOT NULL,
    user_id integer NOT NULL,
    membership_state state NOT NULL DEFAULT 'pending',
    CONSTRAINT group_member_pkey PRIMARY KEY (id),
    CONSTRAINT group_member_group_fkey FOREIGN KEY (group_id)
        REFERENCES "group" (id) 
        ON UPDATE CASCADE
        ON DELETE CASCADE,
    CONSTRAINT group_member_user_fkey FOREIGN KEY (user_id)
        REFERENCES users (id) 
        ON UPDATE CASCADE
        ON DELETE CASCADE
);

DROP TABLE IF EXISTS post CASCADE;
CREATE TABLE post(
    id serial NOT NULL,
    description TEXT NOT NULL,
    date timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
    user_id integer NOT NULL,
    group_id integer,
    CONSTRAINT post_pkey PRIMARY KEY (id),
    CONSTRAINT post_user_id_fkey FOREIGN KEY (user_id)
        REFERENCES users (id) 
        ON UPDATE CASCADE
        ON DELETE CASCADE,
    CONSTRAINT post_group_id_fkey FOREIGN KEY (group_id)
        REFERENCES "group" (id) 
        ON UPDATE CASCADE
        ON DELETE CASCADE
);
DROP TABLE IF EXISTS comment CASCADE;
CREATE TABLE  comment
(
    user_id integer NOT NULL,
    post_id integer NOT NULL,
    content TEXT NOT NULL,
    date timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT comment_pkey PRIMARY KEY (user_id, post_id),
    CONSTRAINT comment_post_fkey FOREIGN KEY (post_id)
        REFERENCES post (id) 
        ON UPDATE CASCADE
        ON DELETE CASCADE,
    CONSTRAINT comment_user_fkey FOREIGN KEY (user_id)
        REFERENCES users (id) 
        ON UPDATE CASCADE
        ON DELETE CASCADE
);

DROP TABLE IF EXISTS "like" CASCADE;
CREATE TABLE "like"
(
    user_id integer NOT NULL,
    post_id integer NOT NULL,
    CONSTRAINT like_pkey PRIMARY KEY (user_id, post_id),
    CONSTRAINT like_post_fkey FOREIGN KEY (post_id)
        REFERENCES post (id) 
        ON UPDATE CASCADE
        ON DELETE CASCADE,
    CONSTRAINT like_user_fkey FOREIGN KEY (user_id)
        REFERENCES users (id) 
        ON UPDATE CASCADE
        ON DELETE CASCADE
);

DROP TABLE IF EXISTS message CASCADE;
CREATE TABLE message(
    id serial NOT NULL ,
    date timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
    content TEXT NOT NULL,
    sender_id integer NOT NULL,
    receiver_id integer NOT NULL,
    CONSTRAINT message_pkey PRIMARY KEY (id),
    CONSTRAINT message_sender_fkey FOREIGN KEY (sender_id)
        REFERENCES users (id)
        ON UPDATE CASCADE
        ON DELETE CASCADE,
    CONSTRAINT message_receiver_fkey FOREIGN KEY (receiver_id)
        REFERENCES users (id) 
        ON UPDATE CASCADE
        ON DELETE CASCADE
);

DROP TABLE IF EXISTS friendship CASCADE;
CREATE TABLE friendship(
    id serial NOT NULL ,
    sender_id integer NOT NULL,
    receiver_id integer NOT NULL,
    friendship_state state NOT NULL DEFAULT 'pending',
    CONSTRAINT friendship_pkey PRIMARY KEY (id),
    CONSTRAINT message_sender_fkey FOREIGN KEY (sender_id)
        REFERENCES users (id)
        ON UPDATE CASCADE
        ON DELETE CASCADE,
    CONSTRAINT message_receiver_fkey FOREIGN KEY (receiver_id)
        REFERENCES users (id) 
        ON UPDATE CASCADE
        ON DELETE CASCADE,
    CONSTRAINT diferent_user_check CHECK (sender_id <> receiver_id)
);

DROP TABLE IF EXISTS notification CASCADE;
CREATE TABLE notification
(
    id serial NOT NULL,
    date timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
    receiver_id integer NOT NULL,
    group_id integer,
    friend_id integer,
    post_id integer,
    CONSTRAINT notification_pkey PRIMARY KEY (id),
    CONSTRAINT notification_receiver_id_fkey FOREIGN KEY (receiver_id)
        REFERENCES users (id) 
        ON UPDATE CASCADE
        ON DELETE CASCADE,
    CONSTRAINT notification_group_id_fkey FOREIGN KEY (group_id)
        REFERENCES "group" (id) 
        ON UPDATE CASCADE
        ON DELETE CASCADE,
    CONSTRAINT notification_friend_id_fkey FOREIGN KEY (friend_id)
        REFERENCES users (id)
        ON UPDATE CASCADE
        ON DELETE CASCADE,
    CONSTRAINT notification_post_id_fkey FOREIGN KEY (post_id)
        REFERENCES post (id) 
        ON UPDATE CASCADE
        ON DELETE CASCADE,
    CONSTRAINT notification_check CHECK (group_id IS NOT NULL AND friend_id IS NULL AND post_id IS NULL OR group_id IS NULL AND friend_id IS NOT NULL AND post_id IS NULL OR group_id IS NULL AND friend_id IS NULL AND post_id IS NOT NULL) NOT VALID
);

DROP TABLE IF EXISTS cards CASCADE;
CREATE TABLE cards (
  id SERIAL PRIMARY KEY,
  name VARCHAR NOT NULL,
  user_id INTEGER REFERENCES users NOT NULL
);

DROP TABLE IF EXISTS items CASCADE;
CREATE TABLE items (
  id SERIAL PRIMARY KEY,
  card_id INTEGER NOT NULL REFERENCES cards ON DELETE CASCADE,
  description VARCHAR NOT NULL,
  done BOOLEAN NOT NULL DEFAULT FALSE
);

-----------------------------------------
-- TRIGGERS
-----------------------------------------

DROP FUNCTION IF EXISTS  add_auto_notification_friend  CASCADE;
CREATE FUNCTION add_auto_notification_friend() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF (state(NEW.friendship_state) = state('pending')) THEN
        INSERT INTO "notification" (receiver_id,friend_id) VALUES (NEW.receiver_id,NEW.sender_id);
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
 
 
CREATE TRIGGER auto_notification_friend
    AFTER INSERT OR UPDATE ON friendship
    FOR EACH ROW
    EXECUTE PROCEDURE add_auto_notification_friend(); 



DROP FUNCTION IF EXISTS  add_auto_notification_group CASCADE;
CREATE FUNCTION add_auto_notification_group() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF (state(NEW.membership_state) = state('pending')) THEN
        INSERT INTO "notification" (receiver_id,group_id) VALUES (NEW.user_id,NEW.group_id);
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER auto_notification_group
    AFTER INSERT OR UPDATE ON group_member
    FOR EACH ROW
    EXECUTE PROCEDURE add_auto_notification_group();
```

**A.2 Database Population**

INSERT INTO "users" (name,email,password,birthday,image,isAdmin) VALUES (
  'John Doe','admin@example.com','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W', '2001-10-05','','false'
); -- Password is 1234. Generated using Hash::make('1234')

INSERT INTO "users" (name,email,password,birthday,image,isAdmin) VALUES (
  'Mario Rui','mario@example.com','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W','2001-10-05','','false'
); -- Password is 1234. Generated using Hash::make('1234')

INSERT INTO "users" (name,email,password,birthday,image,isAdmin) VALUES (
  'Raquel Soares','raquel@example.com','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W','2001-10-05','','false'
); -- Password is 1234. Generated using Hash::make('1234')

INSERT INTO "users" (name,email,password,birthday,image,isAdmin) VALUES (
  'Andre Fernandes','andre@example.com','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W','2001-10-05','','false'
); -- Password is 1234. Generated using Hash::make('1234')


--GROUPS
INSERT INTO "group" (name,photo,creator_id) VALUES ('Adultos','',1);
INSERT INTO "group" (name,photo,creator_id) VALUES ('Jovens','',2);


--GROUPS MEMBERS
INSERT INTO "group_member" (group_id,user_id,membership_state) VALUES (1,3,'accepted');
INSERT INTO "group_member" (group_id,user_id,membership_state) VALUES (1,4,'accepted');


--POSTS
INSERT INTO "post" (description,date,user_id) VALUES ('Hoje publiquei algo', '2022-01-03 10:00:10.245091',2);
INSERT INTO "post" (description,date,user_id) VALUES ('Eu tambem', '2022-01-03 10:01:10.245091',3);
INSERT INTO "post" (description,date,user_id) VALUES ('Que coicidencia', '2022-01-03 10:02:10.245091',4);
INSERT INTO "post" (description,date,user_id) VALUES ('Ahahahaha', '2022-01-03 10:03:10.245091',1);


--FRIENDSHIP
INSERT INTO "friendship" (sender_id,receiver_id,friendship_state) VALUES (1, 2, 'accepted');
INSERT INTO "friendship" (sender_id,receiver_id,friendship_state) VALUES (1, 3, 'accepted');
INSERT INTO "friendship" (sender_id,receiver_id,friendship_state) VALUES (1, 4, 'accepted');

--TO DELETE
INSERT INTO cards VALUES (DEFAULT, 'Things to do', 1);
INSERT INTO items VALUES (DEFAULT, 1, 'Buy milk');
INSERT INTO items VALUES (DEFAULT, 1, 'Walk the dog', true);

INSERT INTO cards VALUES (DEFAULT, 'Things not to do', 1);
INSERT INTO items VALUES (DEFAULT, 2, 'Break a leg');
INSERT INTO items VALUES (DEFAULT, 2, 'Crash the car');






