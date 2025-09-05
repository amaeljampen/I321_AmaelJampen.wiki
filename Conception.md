## Conception des routes

Voici les diffèrentes routes nécessaires à un projet concernant la gestion de pizza:

### Pizzas

| Route | Objectif | Exemple |
|---|---|---|
| GET | Récupèrer toutes les pizzas | GET /pizzas |
| GET | Récupèrer une pizza selon son ID | GET /pizzas/17 |
| POST | Ajouter une pizza | POST /pizzas |
| PATCH | Modifier partiellement un pizza existante (un seul attribut par exemple) | PATCH /pizzas/17 --> Avec corps JSON contenant les modification |
| PUT| Modifier complétement un pizza existante | PATCH /pizzas/17 --> Avec corps JSON contenant les modification |
| DELETE | Supprimer une pizza | DELETE /pizzas/17 |

### Ingrédients
| Route | Objectif | Exemple |
|---|---|---|
| GET | Récupèrer toutes les ingrédients| GET /Ingredients|
| GET | Récupèrer un ingrédient selon son ID | GET /Ingredients/17 |
| POST | Ajouter un ingrédient | POST /Ingredients|
| PATCH | Modifier partiellement un ingrédient existant (un seul attribut par exemple) | PATCH /Ingredients/17 --> Avec corps JSON contenant les modification |
| PUT| Modifier complétement un ingrédient existant | PATCH /Ingredients/17 --> Avec corps JSON contenant les modification |
| DELETE | Supprimer un ingrédient| DELETE /Ingredients/17 |

## Conception DB
<img width="431" height="71" alt="I321_diagrammeMCD drawio" src="https://github.com/user-attachments/assets/158000ea-bba0-4013-a01f-4dea22920a29" />
<img width="738" height="210" alt="I321_diagrammeMLD" src="https://github.com/user-attachments/assets/9f89a82b-7318-4c0d-bf9a-28dc822e1156" />

## Diagramme UML post pizza

<img width="852" height="634" alt="I321_ConceptionUML" src="https://github.com/user-attachments/assets/3bcec86f-2215-4519-9508-c2cb50238632" />



