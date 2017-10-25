# The life of a request
In this section, you will learn how a request is handle by the library.<br>
So, you will learn about all the objects that handle the request, in which order and what are their roles.<br>
## What is a request ?
A request is the inbound data for the server. It is coming from the browser, it is its way of asking something.<br>
For example, the client write a beautiful text about his wife on his browser and want to add it to his blog.<br>
In this case, the browser will process his text with Javascript or anything else and **at then end** of this process will send a request to the server.<br>
So you need to keep in mind that the server DO NOT SEE all the process in the browser but only the output of the browser as a request.<br>
So here the request would be an object would be :<br>
* An url : where the browser send its request
* The text : It is a simple string variable

You see that a request is only a set of variable that the server has to handle correctly.<br>

## The router : What do you want ?
The router is the first object to see the request. Its role is to identify the request.<br>
It analyses the url and identifies what it means.<br>
It determines if this is the url to see a blog article or to edit it or just to see the home page...<br>

## The firewall : Are you allowed to ask this ?
When the router has identified what the url means, the firewall check if the client has the authorization to ask this.<br>
It checks if the client can access this url.<br>
If the user is not allowed, it will blocked him (Return 403).<br>

## The controller : I'm the worker
The controller is the object that will do the work ask by the client.<br>
So if the client wants to see his wife, it will print an image of her.<br>
If he wants to add an article, it will add the article to the database.<br>
The controller is the main aspect of a request. It is where all the work specific for a request is handled.<br>
It is often where you will have all your code.<br>

## To sum up
**httpRequest ** -> (Routeur -> Firewall -> **Controller**) -> **httpResponse**<br>
The three objects above are the main aspect of how the library handles a request.<br>
Of course, there is a lot of sub process but you should always have in mind this basic introduction.<br> 
