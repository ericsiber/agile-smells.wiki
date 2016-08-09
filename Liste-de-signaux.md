Cette page recense un ensemble de signaux, regroupés par catégories.
Vous trouverez également le [support de travail regroupant la totalité des signaux](../blob/master/ressources/SupportSignaux.pdf) ([version .docx](../blog/master/ressources/SupportSignaux.docx))

## Sprint Planning
* Le Scrum Master affecte les User Stories aux membres de l’équipe lors du Sprint Planning.
* Le Product Owner présente (pour la première fois) une série d’écrans / fonctionnalités à réaliser sur le Sprint qui va démarrer. Il laisse l’équipe avec le Scrum Master et leur demande d’estimer. Le lendemain toutes les User Stories sont dans le backlog de Sprint et l’équipe démarre l’itération.
* Le Scrum Master demande à chaque début de Sprint à l’équipe de mettre la User Story la plus simple à la valeur 1 et la plus complexe à la valeur 20, puis de répartir de manière homogène le reste sur la suite de Fibonacci.
* Lors du démarrage d'un projet, Le product owner demande à l'équipe de développement d'estimer la charge, de s'engager sur une date et de s'y tenir quitte à multiplier les heures supplémentaires pour le finaliser.

## Déroulement du Sprint
* Les itérations / Sprints n’ont pas toujours la même durée.
* L’équipe ne finit jamais ses Sprints avec le périmètre initialement prévu, pourtant rien n’a été ajouté au périmètre pendant le Sprint.
* Certains membres de l’équipe travaillent toujours sur la même partie, qu’elle soit technique ou fonctionnelle.
* Une User Story apparaît comme finie, mais le co-équipier évoque le fait d’avoir à rédiger la documentation, les tests, déterminer la configuration pour l’environnement de recette, etc.
* L’équipe ne déplace les tâches qu’à l’occasion du Daily Scrum.
* Les intervenants externes à l’équipe (rappel équipe = Scrum Master + Product Owner + intervenants à temps plein sur le produit réalisé) posent des questions / émettent des commentaires au Daily Scrum.

## Daily Scrum
* Un membre de l’équipe arrive régulièrement en retard pour le Daily Scrum (repoussé progressivement de 9h30 à 10h10), ce qui amène souvent l’équipe à décaler de quelques minutes pour l’attendre.
* Lors du Daily Scrum, les membres de l’équipe s’adressent au Scrum Master et celui-ci intervient régulièrement entre les différentes prises de parole.
* Lors du Daily Scrum, le Scrum Master se charge de déplacer les post-its sur la base de ce que disent les participants.
* Le Product Owner n’est que rarement présent lors du Daily Scrum.
* La plupart des équipiers évoquent lors du Daily Scrum ce qu’ils ont fait et très peu ce qu’ils envisagent de faire. Certains prennent même des notes pour le préparer et s’efforcent de restituer avec exactitude le déroulement de leur journée.
* Un participant au Daily Scrum profite de l’occasion pour dialoguer / régler ses comptes avec un autre participant.
* Lors du Daily Scrum, on observe qu’une partie des participants est assise ou adossée à un bureau.

## Indicateurs
* La colonne “In progress” du tableau Kanban de l’équipe contient deux fois plus de tâches que le nombre de membres de l’équipe.
* Plusieurs jours que le build sur la plateforme d’intégration continue est au rouge et personne ne s’en préoccupe. Chaque développeur rencontre individuellement des difficultés à faire fonctionner le logiciel sur son poste.
* Le product owner est présent à mi temps et impose à l'équipe de développement une série d'outils de tracking des indicateurs projets ainsi que l'utilisation de logiciels de communication à distance.

## Organisation
* L’équipe de test ne partage pas les bureaux avec l’équipe de développement, et intervient essentiellement en fin d’itération.
* Les estimations (story points) sont faites devant le tableau Kanban à l’oral et un ou deux leaders se détachent et donnent systématiquement leur point de vue.
* Après plusieurs Sprints, le Scrum Master explique à l’équipe qu’il a constaté qu’ 1 point de vélocité équivalait à 0.5 jours homme, et challenge désormais les estimations de points d’effort en effectuant la conversion.
* Un Business Analyst à 100% sur le projet a l’habitude de prendre la parole au Daily Scrum, mais son activité n'est pas couverte par le tableau Kanban.
* Les User Stories sont estimées, le Sprint est démarré, il est demandé à chaque développeur démarrant une nouvelle User Story de rédiger avant tout des Critères d’Acceptation et de les faire valider par un testeur avant d’entamer le développement.
* Le Product Owner souhaite avoir accès aux sources du projet en cours de développement.
* Le DSI intervient en cours de projet pour savoir si la date du 10/10/2013 sera tenue pour la fin du projet en cours de développement.

## Revue de Sprint
* Une User Story considérée finie par le développeur est présentée en revue de Sprint (démo) et le Product Owner constate qu’elle est partiellement réalisée.
* Un Business Analyst refuse de préparer / montrer une fonctionnalité lors de la démo, estimant que “c’est à l’équipe de développement de montrer ce qu’elle a fait”.
* Les Testeurs, Business Analyst, et Product Owner émettent beaucoup de remarques / relèvent des points négatifs lors de la démo faite au métier.
* L’équipe n’est pas en mesure de démontrer une User Story en revue de Sprint car il est compliqué de mettre en place le jeu de données nécessaire.

## Rétrospective
* Après la revue de sprint, l’équipe décide d’annuler la rétrospective car le prochain Sprint doit être préparée ainsi que quelques actions post-démo menée.
* L’équipe ressort d’une rétrospective riche en échanges mais sans conclusion, et part prendre un verre pour fêter la fin de sprint. Le lendemain, le nouveau Sprint est lancé.
* Pour gagner du temps, le Scrum Master suggère à chaque membre de l’équipe de lui envoyer par mail sa contribution à la rétrospective... Il agrégera le tout et rédigera un compte-rendu.

## Livraison
* Le client du projet ne veut pas commencer à utiliser l'application en production tant qu'elle n'est pas livrée dans sa version définitive.
* L'équipe a fait valider ses user stories auprès du Product Owner mais des régressions sont identifiées lors de la mise en production. Le Product Owner rejette la responsabilité sur l'équipe.

## Management
* La hiérarchie (ex: le DSI) demande par mail une estimation en j.h du reste à faire sur le projet en cours à l'équipe de développement.
* Le Manager du service valide systématiquement les choix techniques (techno,conception) faits par l'équipe de développement.

## Revue de code
* Un développeur prend la main en début de revue de code et décide de refactorer une partie du code. Ce refactoring dure toute la durée allouée à la revue et les autres développeurs ont perdu le fil.
* Un développeur s'élève contre les autres pour imposer sa façon de voir les choses sur la manière de réécrire la méthode ciblée.
* La revue de code est systématiquement faite par le même développeur faisant office de référent technique.