Comme vu dans la vie d'une requête, le premier acteur à récupérer une requête est le routeur.
Le routeur est l'objet qui gère les routes. Question légitime : c'est quoi une route? 

# C'est quoi une route ?
Lors de ta vie sur le web, tu as du te rendre compte que tu navigue grâce à des urls.<br>
Une route c'est un objet qui associe une url à une fonction (méthode).<br>
Plus précisement, elle associe un **template d'url**.<br>
Pour mieux comprendre voici un exemple. Prenons un cas simple, imaginons que l'on souhaite créer une page de FAQ (Foire aux questions).<br>

On définirait donc la route de la FAQ comme ceci :<br>
* Template = "FAQ/"
* Methode = "faq"

Ainsi l'url "http://www.ensaejunioretudes.fr/FAQ/" afficherait le résultat de la méthode "faq".<br>
On peut imaginer que la fonction faq retourne une page html avec des infos sur EJE.<br>

Il faut remarquer que l'on ne définit pas la racine du site web (http://www.ensaejunioretudes.fr/). Elle est ajoutée automatiquement.<br>
Ce qui est analysé par le routeur c'est le suffixe de l'URL (  *FAQ/*  ).<br>

Attention l'url "http://www.ensaejunioretudes.fr/FAQ", soit le suffixe "FAQ", afficherait une erreur 404.<br>
En effet, l'URL ne correspond pas à la route car il manque le "/" de fin.<br>
Pour gérer le cas avec et sans slash de fin, on utilise la syntaxe des [REGEX de PHP](https://openclassrooms.com/courses/concevez-votre-site-web-avec-php-et-mysql/les-expressions-regulieres-partie-1-2).<br>
Le template est donc "FAQ/?", le point d’interrogation signifie que le caractère précédent est optionnel.<br>

Partons sur un problème plus compliqué mais très classique.<br>
Vous avez un blog, il y a donc plusieurs articles qui sont identifiés par un id entier (Article n°1, n°2...).<br>
L'idée est qu'il va falloir récupérer l'id de l'article dans l'URL. Notre route va donc contenir un paramètre.<br>
On peut vouloir un template du type "Article/{id}/".<br>
Avec une méthode "show_article"<br>
Ainsi l'URL "Article/15/" retournerait le résultat de la fonction show_article avec en paramètre "id=15".<br>

# Coder une route
Voici tous les paramètres d'une route.<br>
* method (string)
* pattern (string)
* level (int)
* controller (string)
* prefix_url (string)
* prefix_name (string)

Pas de panique, je vais expliquer chacun de ses paramètres.<br>

