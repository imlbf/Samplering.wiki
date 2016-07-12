#Items

##Routes
###Return all items
>GET /items

###Create a item

>POST /items

>Parameters
> * nome : string
> * preco : float
> * descricao : string
> * image_url : string

###Return a item

>GET /items/item_id

###Editing a item
>PATCH/PUT /items/item_id
>Parameters
> * nome : string
> * preco : float
> * descricao : string
> * image_url : string