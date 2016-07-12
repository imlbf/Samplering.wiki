#Places

##Routes
###Return all places:
>GET /places

###Return a place:

>GET /places/place_id

###Create a place:

>POST /places

>Parameters:
> * nome : string
> * descricao : string
> * endereco : string
> * image_url : string

###Editing a place:
>PATCH/PUT /places/place_id
>Parameters:
> * nome : string
> * descricao : string
> * endereco : string
> * image_url : string

###Deleting a place:

>DELETE /places/place_id
