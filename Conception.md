## Conception des routes

Voici les diffèrentes routes nécessaires à un projet concernant la gestion de pizza:


| Route | Objectif | Exemple |
|---|---|---|
| GET | Récupèrer toutes les pizzas | GET /pizzas |
| GET | Récupèrer une pizza selon son ID | GET /pizzas/17 |
| POST | Ajouter une pizza | POST /pizzas |
| PATCH | Modifier partiellement un pizza existante (un seul attribut par exemple) | PATCH /pizzas/17 --> Avec corps JSON contenant les modification |
| PUT| Modifier complétement un pizza existante | PATCH /pizzas/17 --> Avec corps JSON contenant les modification |
| DELETE | Supprimer une pizza | DELETE /pizzas/17 |

## Conception DB
<img width="431" height="71" alt="I321_diagrammeMCD drawio" src="https://github.com/user-attachments/assets/158000ea-bba0-4013-a01f-4dea22920a29" />

