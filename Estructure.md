Welcome to the momentastik_api wiki!

# Basic structure of the database:

//Initial tables


TypeUser(type)
User(id,name,email,userConfirmed,password,accountEnable)
ScoreCommentEvent(idUser,idEvent,score,date,text)
ScoreCommentPlace(idUser,idPlace,score,date,text)
Factura(id,price,maxUsers)
FavouritePlace(id,date)
FavouriteEvent(id,date)
Event(id,title,subtitle,description,long,lat,scoreGlobal,tlf,email)
Card(id,title,urlImage,idFather)
Place(id,name,long, lat ,description)
ImageEvent(urlImage)
ImagePlace(urlImage)
