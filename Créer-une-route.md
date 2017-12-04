# Sommaire :
* [C'est quoi une route](#cest-quoi-une-route-)
* Coder une route
  * [Les paramètres d'une route](#les-param%C3%A8tres-dune-route)
  * En PHP
    * [Le fichier](#le-fichier)
    * [Le minimum](#le-minimum)
    * [La basique](#la-basique)
    * [Avec paramètres](#avec-param%C3%A8tres)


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
## Les paramètres d'une route
Voici tous les paramètres d'une route.<br>
* **name (string) :**<br>
Le nom de la route.
* **method (string) :**<br>
Le nom de la méthode a appeler.
* **pattern (string) :**<br>
Le pattern de la route. Soit une REGEX PHP.
* **constructor (string) :**<br>
Le constructeur est une string qui permet de construire l'URL.<br>
Il est utilisé lorsque que l'on veut l'URL d'une route pour faire un lien sur notre page.<br>
* **level (int) :**<br>
Le level de l'utilisateur minimum pour accéder à la route. Une page administrateur serait de niveau 2.
* **controller (string) :**<br>
Toute méthode appartient à un objet, qui ici se nomme un controller.<br>
Ce paramètre est donc le nom du Controller ayant la méthode.<br>


Les paramètres suivant ne sont pas spécifique à une route mais à un groupe de route (module).<br>
Par exemple, il y a le module administrateur.<br>
Toutes les routes commencent par "Admin/" et leurs noms commencent par "Admin"<br>
Cela permet de ne pas réécrire à chaque fois pour toutes les routes du modules les préfixes.<br>
En soit, ces paramètres pourraient ne pas exister.


* **prefix_url (string) :**<br>
Cette string est rajoutée au début des variables _**pattern**_ et _**constructor**_.
* **prefix_name (string) :**<br>
Cette string est rajoutée au début des variables _**name**_.

## En PHP

### Le fichier

### Le minimum

### La basique

### Avec paramètres

