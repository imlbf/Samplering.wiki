#Items

##Routes:
###Return all items:
>GET /items

###Return a item:

>GET /items/item_id

###Create a item:

>POST /items

>Parameters:
> * nome : string
> * preco : float
> * descricao : string
> * image_url : string

###Editing a item:
>PATCH/PUT /items/item_id
>Parameters:
> * nome : string
> * preco : float
> * descricao : string
> * image_url : string

###Deleting a item:

>DELETE /items/item_id
