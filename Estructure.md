Welcome to the momentastik_api wiki!

# Basic structure of the database:


//Initial tables


TypeUser(type)


User(id,name,email,userConfirmed,password,accountEnable, **typeUser**)




ScoreCommentEvent(id,score,date,text, **idUser**, **idEvent**)


ScoreCommentPlace(id,score,date,text, **idUser**, **idPlace**)




FavouritePlace(id,date, **idUser**, **idPlace**)


FavouriteEvent(id,date, **idUser**, **idEvent**)




Event(id,title,subtitle,description,date,long,lat,scoreGlobal,tlf,email,price,maxUsers, **idPlace**, **idUser**)


Card(id,title,urlImage, idFather)


Place(id,name,long, lat ,description)


ImageEvent(id, urlImage, **idEvent**)


ImagePlace(id, urlImage, **idPlace**)

## NUEVAS CLASES RELACIONALES

R_Card_User(**idCard**, **idUser**)


R_User_Event_2(**idUser**, **idEvent**)


R_Card_Place(**idPlace**, **idCard**)


R_Card_Event(**idEvent**, **idCard**)


# Tipo Usuario (Admin, Moderador)


R_TypeUSer_User (type, **id**)

//Comentarios


R_ScoreCommentPlace_User (**idComment**, idUser)


R_ScoreCommentPlage_Place (**idComment**, idPlace)

R_ScoreCommentPlace_User (**idComment**, idUser)


R_ScoreCommentPlage_Event (**idComment**, idEvent)

//Imagenes de lugar/evento


R_ImagePlace_Place(idPlace, **idImage**)


R_ImageEvent_Event(idEvent, **idImage**)


//Cartas para eventos/lugares


R_Card_Place(idCard, idPlace)


R_Card_Event(idEvent, idPlace)


// Favoritos de usuario


R_FavouriteEvent_User(**idFavouriteEvent**, idUser)


R_FavouriteEvent_Event(**idFavouriteEvent**, idEvent)

R_FavouritePlace_User(**idFavouritePlace**, idUser)


R_FavouritePlace_Place(**idFavouritePlace**, idPlace)

//Lista de cartas de usuario


R_Card_User(idCard, idUser)

//Evento en un lugar


R_Event_Place(**idEvent**, idPlace)

//Crea evento un usuario


R_User_Event_1(idUser, **idEvent**)

//Asiste a un evento


R_User_Event_2(idUser, idEvent)


R_Card_Place(**idPlace**, **idCard**)


R_Card_Event(**idEvent**, **idCard**)


