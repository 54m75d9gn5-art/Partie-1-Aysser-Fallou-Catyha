# Projet bases de données – CTF
## Partie 1 : choix du sujet et MCD

### 1. Sujet choisi

Nous avons choisi le sujet 1 : une plateforme de compétitions de cybersécurité de type CTF (Capture The Flag).

La plateforme permet de gérer les participants, les équipes, les événements, les épreuves, les soumissions de flags, les indices et les scores.

### 2. Règles de gestion retenues

- Un participant possède un pseudo unique et une adresse e-mail unique. Son mot de passe est conservé sous forme d'empreinte hachée.
- Un participant est soit joueur, soit organisateur. Il ne peut pas avoir les deux rôles.
- Un joueur peut appartenir à zéro ou une équipe. Une équipe compte de 1 à 5 joueurs.
- Une équipe est créée par un joueur qui en devient le capitaine. Le capitaine est donc membre de son équipe.
- La date à laquelle un joueur rejoint son équipe est conservée.
- Un organisateur crée les événements. Chaque événement est créé par un seul organisateur.
- Une équipe peut s'inscrire à plusieurs événements et un événement peut accueillir plusieurs équipes. La date d'inscription est conservée.
- Une équipe peut être disqualifiée d'un événement. La date et le motif sont conservés.
- Un événement contient au moins une épreuve. Chaque épreuve appartient à un seul événement et est créée par un organisateur.
- Une épreuve possède un titre, un énoncé, une difficulté, un nombre de points et un flag stocké sous forme hachée.
- Chaque épreuve relève d'un domaine de cybersécurité. Le nom d'un domaine est unique.
- Un joueur peut faire plusieurs soumissions pour une même épreuve. Chaque soumission conserve la date et l'heure, le flag proposé et le résultat.
- Une soumission est associée à l'équipe du joueur pour l'événement concerné. L'équipe doit être inscrite à l'événement.
- Une épreuve ne rapporte ses points qu'une seule fois à une équipe, même si plusieurs membres la valident.
- Une épreuve peut avoir zéro ou plusieurs indices. Chaque indice possède un texte et un coût en points.
- Une équipe peut débloquer plusieurs indices. La date de chaque déblocage est conservée.

### 3. Entités et attributs

| Entité | Identifiant | Autres attributs |
|---|---|---|
| PARTICIPANT | id_participant | pseudo (unique), email (unique), empreinte_mdp, date_inscription, pays (facultatif) |
| JOUEUR | id_participant | aucun attribut supplémentaire |
| ORGANISATEUR | id_participant | aucun attribut supplémentaire |
| EQUIPE | id_equipe | nom_equipe (unique) |
| EVENEMENT | id_evenement | nom, description, date_heure_debut, date_heure_fin |
| EPREUVE | id_epreuve | titre, enonce, difficulte, points, flag_hache |
| DOMAINE | nom_domaine | aucun autre attribut |
| SOUMISSION | id_soumission | date_heure, flag_propose, resultat |
| INDICE | id_indice | texte, cout_points |

Les identifiants techniques permettent de distinguer les objets même si leurs autres attributs changent. Le pseudo, l'e-mail, le nom d'équipe et le nom de domaine sont également uniques selon les règles du sujet.

### 4. Associations et cardinalités

- **Appartient** entre JOUEUR et EQUIPE : un joueur appartient à 0 ou 1 équipe ; une équipe possède de 1 à 5 joueurs. L'association porte la date d'arrivée du joueur.
- **Capitaine** entre JOUEUR et EQUIPE : une équipe a exactement un capitaine ; un joueur peut être capitaine de 0 ou plusieurs équipes au cours de l'historique. Le capitaine doit aussi être membre de l'équipe qu'il a créée.
- **Crée** entre ORGANISATEUR et EVENEMENT : un événement est créé par un seul organisateur ; un organisateur peut créer 0 à plusieurs événements.
- **Inscription** entre EQUIPE et EVENEMENT : une équipe peut s'inscrire à 0 ou plusieurs événements et un événement peut recevoir 0 ou plusieurs équipes. L'association porte la date d'inscription et, si besoin, la date de disqualification et son motif.
- **Propose** entre EVENEMENT et EPREUVE : un événement possède 1 à plusieurs épreuves ; une épreuve appartient à un seul événement.
- **Rédige** entre ORGANISATEUR et EPREUVE : une épreuve est créée par un seul organisateur ; un organisateur peut créer 0 à plusieurs épreuves.
- **Relève de** entre DOMAINE et EPREUVE : une épreuve relève d'un seul domaine ; un domaine peut concerner 0 à plusieurs épreuves.
- **Effectue** entre JOUEUR et SOUMISSION : une soumission est effectuée par un seul joueur ; un joueur peut effectuer 0 à plusieurs soumissions.
- **Concerne** entre EPREUVE et SOUMISSION : une soumission concerne une seule épreuve ; une épreuve peut recevoir 0 à plusieurs soumissions.
- **Est faite pour** entre EQUIPE et SOUMISSION : une soumission est comptabilisée pour une seule équipe ; une équipe peut avoir 0 à plusieurs soumissions.
- **Possède** entre EPREUVE et INDICE : un indice appartient à une seule épreuve ; une épreuve peut avoir 0 à plusieurs indices.
- **Débloque** entre EQUIPE et INDICE : une équipe peut débloquer 0 à plusieurs indices et un indice peut être débloqué par 0 à plusieurs équipes. L'association porte la date de déblocage.

### 5. Choix de modélisation

**Participant, Joueur et Organisateur**

Participant contient les informations communes aux deux rôles. Joueur et Organisateur sont des spécialisations de Participant. Cela évite de répéter le pseudo, l'e-mail et les informations de connexion. La spécialisation est totale et exclusive : chaque participant est exactement un joueur ou un organisateur.

**Inscription**

L'inscription est une association entre EQUIPE et EVENEMENT, car elle représente le lien entre ces deux objets. Elle porte des informations propres à ce lien : la date d'inscription et les informations de disqualification. Une même équipe ne peut avoir qu'une inscription pour un même événement.

**Soumission**

Une soumission est une entité à part entière, car un joueur peut envoyer plusieurs tentatives pour une même épreuve. Chaque tentative doit être conservée séparément avec sa date, son flag et son résultat. Elle est reliée au joueur, à l'épreuve et à l'équipe pour laquelle elle est faite.

**Domaine et Indice**

Le domaine est une entité séparée, car plusieurs épreuves peuvent partager le même domaine et le nom du domaine est unique. L'indice est aussi une entité séparée, car une épreuve peut en proposer plusieurs et chaque indice possède son propre texte et son coût.

**Score**

Le score n'est pas stocké comme un attribut fixe. Il est calculé à partir des épreuves validées et des indices débloqués. Cela évite de conserver une valeur qui pourrait devenir incohérente après une nouvelle soumission ou un nouveau déblocage.

### 6. Règles complémentaires à contrôler

Certaines règles ne sont pas exprimées uniquement par les cardinalités du MCD. Elles devront être contrôlées lors de l'implémentation :

- le capitaine d'une équipe doit faire partie de cette équipe ;
- le nombre de membres d'une équipe doit rester entre 1 et 5 ;
- une équipe ne peut être inscrite qu'une seule fois au même événement ;
- une soumission doit concerner une épreuve de l'événement auquel l'équipe est inscrite ;
- le joueur qui soumet doit être membre de l'équipe indiquée ;
- une soumission ne peut être faite que pendant l'événement ;
- une épreuve validée ne rapporte ses points qu'une fois à l'équipe ;
- le score est égal à la somme des points des épreuves validées, moins le coût des indices débloqués ;
- en cas d'égalité, l'équipe qui a atteint son score en premier est mieux classée.

### 7. Normalisation en 3FN

Le modèle est conçu pour respecter les trois premières formes normales.

**1FN :** chaque attribut contient une seule valeur. Par exemple, les membres d'une équipe ne sont pas stockés dans une liste dans EQUIPE : ils sont représentés par l'association entre JOUEUR et EQUIPE. Les soumissions et les indices sont également séparés.

**2FN :** les attributs dépendent de l'identifiant entier de leur entité. Les informations d'une soumission dépendent de `id_soumission`. Les informations d'une équipe dépendent de `id_equipe`. Les dates d'inscription dépendent du couple équipe-événement et la date de déblocage dépend du couple équipe-indice.

**3FN :** aucun attribut non identifiant ne dépend d'un autre attribut non identifiant. Par exemple, les informations du domaine sont stockées dans DOMAINE et non répétées dans EPREUVE. Les informations communes aux joueurs et organisateurs sont stockées dans PARTICIPANT. Le score est calculé et n'est pas dupliqué dans plusieurs lignes.

Le modèle évite donc les répétitions d'informations et limite les anomalies d'insertion, de modification et de suppression.

### 8. Fichiers du dépôt

- `README.md` : explication du sujet, des règles métier et des choix de modélisation.
- `mcd.png` : représentation graphique du MCD.
- `mcd.dot` : fichier source du schéma, modifiable avec Graphviz.

Le MCD devra être vérifié dans un outil de modélisation avant le rendu final. La capture `mcd.png` est fournie pour illustrer le modèle dans ce rapport.
## Partie 2 : MLD

- **EQUIPE** (**eq_id**, eq_nom, #pa_id_capitaine)
- **PARTICIPANT** (**pa_id**, pa_pseudo, pa_email, pa_mdp_hash, pa_date_inscription, pa_pays, pa_role, #eq_id, eq_date_adhesion)
- **EVENEMENT** (**ev_id**, ev_nom, ev_description, ev_date_debut, ev_date_fin, #pa_id_organisateur)
- **INSCRIPTION** (**#eq_id**, **#ev_id**, in_date_inscription, in_disqualifiee, in_date_disqualification, in_motif_disqualification)
- **DOMAINE** (**do_id**, do_nom)
- **EPREUVE** (**ep_id**, ep_titre, ep_enonce, ep_difficulte, ep_points, ep_flag_hash, #ev_id, #do_id, #pa_id_organisateur)
- **INDICE** (**ind_id**, ind_texte, ind_cout, #ep_id)
- **DEBLOCAGE_INDICE** (**#eq_id**, **#ind_id**, de_date_deblocage)
- **SOUMISSION** (**so_id**, so_date_heure, so_flag_propose, so_resultat, #pa_id_joueur, #ep_id)
## Partie 2 : MLD

