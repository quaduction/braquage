# Scénario

Cette section présente le scénario de l’interactivité du projet.


<!-- Pour chaque étape/scène : une image avec du texte descriptif et une explication de la transition -->

<!--
Éléments du scénarimage
Séquence visuelle
Chaque scène ou séquence du scénarimage doit être clairement illustrée, montrant les éléments visuels qui seront projetés ou affichés. Cette séquence visuelle peut inclure des captures d'écran, des croquis ou des rendus 3D, en fonction des besoins du projet.

Points d'interaction
Le scénarimage dans un cadre interactif inclut les moments où l'utilisateur interagit avec l'installation. Ces points d’interaction doivent être représentés graphiquement pour indiquer comment et quand l’utilisateur influencera la progression du récit ou des effets visuels et sonores.

Évolution du récit
Comme pour le scénario narratif, le scénarimage doit montrer la progression de l’histoire ou de l’expérience au fil des interactions. Il permet de visualiser comment l’installation évolue en fonction des actions de l'utilisateur, avec des embranchements possibles selon ses choix.

Retour visuel et sensoriel
Le scénarimage doit inclure des annotations ou des visuels montrant les réponses visuelles, sonores ou tactiles à chaque interaction. Cela peut inclure des changements d’éclairage, des transitions vidéo, ou des effets sonores qui réagissent aux actions de l’utilisateur.
-->

## Scène #1 : Menu principal

![](./img/menuprincipal.png)

**Ce que l’interacteur voit :**
- Un menu avec un deux boutons centrés au milieu, jouer et quitter

**Ce que l’interacteur entend :**
- Une musique d'ambiance engageante

#### Tableau des automatisations
| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| ------------- | ------------ | ------------ | ---------------- |
|               |              |              |                  |

#### Tableau des actions
| Verbe d’action   | Condition / contexte    | Effet visuel                    | Effet sonore   | Effet interactif                 |
| ---------------- | ----------------------- | ------------------------------- | -------------- | -------------------------------- |
| Boutons menu     |  Appuyer sur un bouton  |  Le bouton devient plus foncé   |  Un tic        |  Une transition à un autre menu  |


### Conducteur
![](./img/conducteur.png)
![](./img/physiqueconducteur.png)

**Ce que l’interacteur voit :**
- Le clavier directement devant eux. 
- La projection avec l'interface (pv, kilometres)et la route.

**Ce que l’interacteur entend :**
- Le son de la voiture.
- Le ding lorsque le mot écrit est correct.

#### Tableau des automatisations
| Déclenchement                            | Effet visuel                                                   | Effet sonore                                                     | Effet interactif                                                                               |
| ---------------------------------------- | -------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Pv atteint 0                             | Une fênetre surgissante indiquant une mort                     | Ambiance triste                                                  | Bouton Rejouer                                                                                 |
| Temps atteint                            | Une fênetre surgissante indiquant une victoire                 | Ambiance heureuse                                                | Bouton Rejouer                                                                                 |
| Passage du temps / vitesse de la voiture | De nouveaux mots apparaiisent sur l'écran de plus en plus vite | Le son de voiture devient plus fort, correspondant à la vitesse  | Les mots disponibles à écrire doivent être complétés plus rapidement pour maintenir la vitesse |
| Vie basse (moins de 20pv)                | Bordure d'écran clignote rouge                                 | Ambiance stressante                                              | Envoie l'information au support                                                                |

#### Tableau des actions
| Verbe d’action | Condition / contexte   | Effet visuel                          | Effet sonore                    | Effet interactif                |
| -------------- | ---------------------- | ------------------------------------- | ------------------------------- | ------------------------------- |
| Écrire         |  Le mot correspondant  |  Feedback de clavier sur l'interface  |  Ding quand le mot est correct  |  La voiture continue à avancer  |

### Tireurs

![](./img/tireur.png)
![](./img/physiquetireur1.png)

**Ce que l’interacteur voit :**
- Son arme (en réel, pointeur).
- La projection avec l'interface (pv, munitions) et la route.
- La route de côté (vue siège passager) dans la projection.
- Les voitures de police (ennemis) dans la projection.

**Ce que l’interacteur entend :**
- Le son de la voiture.
- Le son des voitures de police.
- La sirène de la voiture de police.
- Le son des tirs de balles.

#### Tableau des automatisations
| Déclenchement              | Effet visuel                                          | Effet sonore                 | Effet interactif                                 |
| -------------------------- | ----------------------------------------------------- | ---------------------------- | ------------------------------------------------ |
| Temps                      | Un véhicule ennemi monte au niveau du véhicule joueur | Des sons de sirène de police | Un véhicule ennemi est en jeu et peut être ciblé |
| Vie basse (moins de 20pv)  | Bordure d'écran clignote rouge                        | Ambiance stressante          | Envoie l'information au support                  |
| Pv atteint 0               | Une fênetre surgissante indiquant une mort            | Ambiance triste              |           |
| Temps atteint              | Une fênetre surgissante indiquant une victoire        | Ambiance heureuse            |      |

#### Tableau des actions
| Verbe d’action | Condition / contexte   | Effet visuel                                             | Effet sonore                                        | Effet interactif                          |
| -------------- | ---------------------- | -------------------------------------------------------- | --------------------------------------------------- | ----------------------------------------- |
| Tirer          |  Sur les cibles        |  La voiture de police correspondante s'arrête / explose  |  Son de tir et son de toucher la voiture si touché  |  La voiture du joueur continue à avancer  |

<<<<<<< HEAD
Le tireur 2 dispose de la même scène que le tireur 1 de l'autre côté.
=======

### Tableau des actions
| Verbe d’action  | Condition / contexte  | Effet visuel                                             | Effet sonore                                        | Effet interactif                          |
| --------------- | --------------------- | -------------------------------------------------------- | --------------------------------------------------- | ----------------------------------------- |
| Tirer           |  Sur les cibles       |  La voiture de police correspondante s'arrête / explose  |  Son de tir et son de toucher la voiture si touché  |  La voiture du joueur continue à avancer  |

>>>>>>> 4b63ea8 (Mise en page refaite)

### Support

![](./img/physiquesupport.png)

**Ce que l’interacteur voit :**
- Les tables des autres joueurs avec capteurs
- Sa propre table avec objets avec code QR au dessus

**Ce que l’interacteur entend :**
- Le son de la voiture.
- Un ding lorsque les munitions/soins sont reçu par les autre joueurs.

#### Tableau des automatisations
| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| ------------- | ------------ | ------------ | ---------------- |
|               |              |              |                  |

#### Tableau des actions
| Verbe d’action      | Condition / contexte                  | Effet visuel                                             | Effet sonore                                                                                | Effet interactif                                   |
| ------------------- | ------------------------------------- | ------------------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------- |
| Déposer soin        |  Sur la table du joueur correspondant |  L'interface du joueur correspondant tourne au vert et revient à la normale.  |  Un ding lorsque les munitions/soins sont reçu par les autre joueurs.  |  Les PVs du joueur correspondant augmentent        |
<<<<<<< HEAD
| Déposer munitions   |  Sur la table du joueur correspondant |  L'interface du joueur correspondant tourne au vert et revient à la normale.  |  Un ding lorsque les munitions/soins sont reçu par les autre joueurs.  |  Les munitions du joueur correspondant augmentent  |
=======
| Déposer munitions   |  Sur la table du joueur correspondant |  L'interface du joueur correspondant tourne au vert et revient à la normale.  |  Un ding lorsque les munitions/soins sont reçu par les autre joueurs.  |  Les munitions du joueur correspondant augmentent  |

>>>>>>> 4b63ea8 (Mise en page refaite)
