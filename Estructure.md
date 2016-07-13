Welcome to the momentastik_api wiki!

# Basic structure of the database:
![BBDD_Diagram](https://github.com/momentastik/momentastik_api/blob/develop/Documents/Diagrama-De-Clases-Momentastik%20(3).png)

## Initial tables


`TypeUser(type)`


`User(id,name,email,userConfirmed,password,accountEnable, **typeUser**)`




`ScoreCommentEvent(id,score,date,text, **idUser**, **idEvent**)`


`ScoreCommentPlace(id,score,date,text, **idUser**, **idPlace**)`




`FavouritePlace(id,date, **idUser**, **idPlace**)`


`FavouriteEvent(id,date, **idUser**, **idEvent**)`




`Event(id,title,subtitle,description,date,long,lat,scoreGlobal,tlf,email,price,maxUsers, **idPlace**, **idUser**)`


`Card(id,title,urlImage, idFather)`


`Place(id,name,long, lat ,description)`


`ImageEvent(id, urlImage, **idEvent**)`


`ImagePlace(id, urlImage, **idPlace**)`

## New tables after relational process

`R_Card_User(**idCard**, **idUser**)`


`R_User_Event_2(**idUser**, **idEvent**)`


`R_Card_Place(**idPlace**, **idCard**)`


`R_Card_Event(**idEvent**, **idCard**)`


## User type (Admin, Moderador)


`R_TypeUSer_User (type, **id**)`

## Comments


`R_ScoreCommentPlace_User (**idComment**, idUser)`


`R_ScoreCommentPlage_Place (**idComment**, idPlace)`

`R_ScoreCommentPlace_User (**idComment**, idUser)`


`R_ScoreCommentPlage_Event (**idComment**, idEvent)`

## Place and events images


`R_ImagePlace_Place(idPlace, **idImage**)`


`R_ImageEvent_Event(idEvent, **idImage**)`


## Cards places and events


`R_Card_Place(idCard, idPlace)`


`R_Card_Event(idEvent, idPlace)`


## Favourites


`R_FavouriteEvent_User(**idFavouriteEvent**, idUser)`


`R_FavouriteEvent_Event(**idFavouriteEvent**, idEvent)`

`R_FavouritePlace_User(**idFavouritePlace**, idUser)`


`R_FavouritePlace_Place(**idFavouritePlace**, idPlace)`

## List cards of the user


`R_Card_User(idCard, idUser)`

## Event in a place


`R_Event_Place(**idEvent**, idPlace)`

## User creates an event


`R_User_Event_1(idUser, **idEvent**)`

## User assists to an event


`R_User_Event_2(idUser, idEvent)`


`R_Card_Place(**idPlace**, **idCard**)`


`R_Card_Event(**idEvent**, **idCard**)`

