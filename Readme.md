# Modélisation - Sélection d'équipe et gestion des matchs

## 1. Approche procédurale / base de données : MCD

```mermaid
erDiagram
    JOUEUR {
        int id_joueur PK
        string nom
        string prenom
        string num_licence
        date date_naissance
        float taille
        float poids
        string statut "Actif | Blessé | Suspendu | Absent"
    }

    COMMENTAIRE {
        int id_commentaire PK
        int id_joueur FK
        text contenu
        datetime date_creation
    }

    MATCH {
        int id_match PK
        datetime date_heure
        string equipe_adverse
        string lieu "Domicile | Extérieur"
        string resultat "Victoire | Défaite | Nul | NULL"
    }

    PARTICIPATION {
        int id_joueur PK,FK
        int id_match PK,FK
        string poste
        string role "Titulaire | Remplaçant"
        int note "1 à 5 (après match)"
    }

    JOUEUR ||--o{ COMMENTAIRE : "reçoit (1,1 / 0,n)"
    JOUEUR ||--o{ PARTICIPATION : "participe (0,n)"
    MATCH ||--o{ PARTICIPATION : "concerne (0,n)"
```

### Règles de gestion
* **Feuille de match** : proposer uniquement les matchs à venir (`date_heure > maintenant` et `resultat IS NULL`) et les joueurs avec `statut = 'Actif'`.
* **Évaluation** : renseigner `note` après la fin du match pour chaque participant.
* **Statistiques** : calculer le bilan global (nombre et pourcentage de victoires, défaites et matchs nuls) sur les matchs terminés, et pour chaque joueur son statut actuel, son meilleur poste en moyenne, son nombre de titularisations, son nombre de remplacements, la moyenne de ses notes, sa série de matchs consécutifs participés et son pourcentage de matchs gagnés parmi ceux joués.

---

## 2. Approche POO : diagramme de classes métiers

```mermaid
classDiagram
    direction TB

    class StatutJoueur {
        <<enumeration>>
        ACTIF
        BLESSE
        SUSPENDU
        ABSENT
    }

    class LieuMatch {
        <<enumeration>>
        DOMICILE
        EXTERIEUR
    }

    class ResultatMatch {
        <<enumeration>>
        VICTOIRE
        DEFAITE
        NUL
    }

    class RoleJoueur {
        <<enumeration>>
        TITULAIRE
        REMPLACANT
    }

    class Joueur {
        -int idJoueur
        -String nom
        -String prenom
        -String numeroLicence
        -Date dateNaissance
        -float taille
        -float poids
        -StatutJoueur statut
        -List~Commentaire~ commentaires
        +ajouterCommentaire(String contenu) void
        +modifierStatut(StatutJoueur nouveauStatut) void
        +estActif() boolean
    }

    class Commentaire {
        -int idCommentaire
        -String contenu
        -Date dateCreation
    }

    class Match {
        -int idMatch
        -Date dateHeure
        -String equipeAdverse
        -LieuMatch lieu
        -ResultatMatch resultat
        -List~Participation~ participations
        +estAVenir() boolean
        +estTermine() boolean
        +definirResultat(ResultatMatch resultat) void
        +ajouterJoueur(Joueur joueur, String poste, RoleJoueur role) void
    }

    class Participation {
        -String poste
        -RoleJoueur role
        -Integer note
        -Joueur joueur
        -Match match
        +evaluer(int note) void
    }

    class BilanEquipe {
        -int victoires
        -int defaites
        -int nuls
        -float pourcentageVictoires
        -float pourcentageDefaites
        -float pourcentageNuls
    }

    class StatistiqueJoueur {
        -Joueur joueur
        -StatutJoueur statutActuel
        -String meilleurPoste
        -int nbTitularisations
        -int nbRemplacements
        -Float moyenneEvaluation
        -int matchsConsecutifs
        -float pourcentageVictoires
    }

    class StatistiquesService {
        +calculerBilanEquipe(List~Match~ matchs) BilanEquipe
        +calculerStatistiquesJoueurs(List~Joueur~ joueurs, List~Match~ matchs) List~StatistiqueJoueur~
    }

    Joueur "1" --> "0..*" Commentaire : reçoit
    Joueur --> StatutJoueur : possède
    Match --> LieuMatch : se joue à
    Match --> ResultatMatch : a pour résultat
    Participation --> RoleJoueur : occupe le rôle
    Joueur "1" --> "0..*" Participation : participe à
    Match "1" --> "0..*" Participation : regroupe
    StatistiquesService ..> Match : analyse
    StatistiquesService ..> Joueur : analyse
    StatistiquesService ..> BilanEquipe : produit
    StatistiquesService ..> StatistiqueJoueur : produit
```
yyy