# curseur_unity6

Exemple de curseur 2D pouvant être contrôlé au clavier, à la souris ou par un signal externe (ex. OSC).

Dans la scène d'exemple, le curseur est contrôlé avec les flêches du clavier et le clique est simulé avec la touche espace.

## Configuration du curseur

Le script **Curseur** doit être placé sur le GameObject qui sert de curseur. Cet objet doit aussi posséder :

- un **Collider 2D** (par exemple un *Circle Collider 2D*) réglé en **Is Trigger** ;
- un **Rigidbody 2D** avec **Body Type = Kinematic** (et idéalement *Gravity Scale = 0*).


### API publique du curseur

| Méthode | Description |
|---|---|
| `MoveX(float deltaX)` | Déplace le curseur horizontalement. |
| `MoveY(float deltaY)` | Déplace le curseur verticalement. |
| `Trigger()` | Déclenche toutes les zones se trouvant actuellement sous le curseur. |

Ces méthodes sont conçues pour être appelées depuis n'importe quelle source d'entrée : un gestionnaire de clavier intégré, une réception OSC, un script de souris, etc.

## Configuration des zones interactives

Toute zone interactive doit avoir :

- un **Collider 2D** avec l'option **Is Trigger** activée ;
- un script sur mesure qui étend **ZoneCurseur** — voir l'exemple **ZoneCurseurExemple**.

Le un script sur mesure peut définir selon le comportement voulu :

| Méthode | Appelée quand… |
|---|---|
| `OnCurseurEnter(Curseur c)` | le curseur entre dans la zone  |
| `OnCurseurExit(Curseur c)` | le curseur quitte la zone  |
| `OnCurseurTrigger(Curseur c)` | `Trigger()` est appelé alors que la zone est sous le curseur et le curseur est déclenché. |
