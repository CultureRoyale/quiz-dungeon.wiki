# Wiki Quiz Dungeon

## Diagramme
```mermaid
erDiagram
    USER ||--|| DUNGEON : "possède"
    USER ||--o{ COMBAT : "participe"
    USER ||--o{ USER_QUESTION : "débloque"
    QUESTION ||--o{ USER_QUESTION : "est_débloquée_par"
    DUNGEON ||--o{ DUNGEON_QUESTION : "contient"
    QUESTION ||--o{ DUNGEON_QUESTION : "est_dans"
    BOSS ||--o{ COMBAT : "est_combattu"
    USER ||--o{ USER_ACHIEVEMENT : "obtient"
    ACHIEVEMENT ||--o{ USER_ACHIEVEMENT : "est_obtenu_par"
    USER ||--o{ DUNGEON : "attaque_actuellement"

    USER {
        Long id PK
        String username UK
        String password
        int level
        int xp
        int maxHp
        int currentHp
        int gold
        int stolenGold
        int bossKills
        int dungeonsLooted
        LocalDateTime createdAt
        int attack "Transient"
        LocalDateTime currentOpponentDungeonAssignedAt
    }

    QUESTION {
        Long id PK
        String externalId UK
        String questionText
        String correctAnswer
        String badAnswer1
        String badAnswer2
        String badAnswer3
        String category
        String difficulty "FACILE-MOYEN-DIFFICILE"
    }

    BOSS {
        Long id PK
        String name
        int position UK
        String difficulty "FACILE-MOYEN-DIFFICILE"
        int maxHp
        String categories
        int nbCategories
        int goldReward
        String imagePath
        int attack
    }

    DUNGEON {
        Long id PK
        Long userId FK
        String name
        String cosmeticTheme "default"
        int damageBoost
    }

    USER_QUESTION {
        Long id PK
        Long userId FK
        Long questionId FK
        LocalDateTime unlockedAt
    }

    DUNGEON_QUESTION {
        Long id PK
        Long dungeonId FK
        Long questionId FK
        int position
    }

    COMBAT {
        Long id PK
        Long userId FK
        String type "BOSS-RAID"
        Long bossId FK
        Long targetUserId FK
        String result "VICTOIRE-DEFAITE"
        int damageDealt
        int hpLost
        int goldEarned
        int xpEarned
        LocalDateTime timestamp
    }

    ACHIEVEMENT {
        Long id PK
        String name
        String description
        String iconPath
        String conditionType
        int conditionValue
    }

    USER_ACHIEVEMENT {
        Long id PK
        Long userId FK
        Long achievementId FK
        LocalDateTime unlockedAt
    }
```

## Entités

### User
Représente un joueur inscrit dans le jeu.

**Attributs :**
- `id` : Identifiant unique
- `username` : Nom d'utilisateur (unique)
- `password` : Mot de passe hashé (BCrypt)
- `level` : Niveau du joueur
- `xp` : Points d'expérience actuels
- `maxHp` : Points de vie maximum
- `currentHp` : Points de vie actuels
- `gold` : Monnaie du jeu
- `stolenGold` : Or volé aux autres joueurs
- `bossKills` : Nombre de boss vaincus
- `dungeonsLooted` : Nombre de donjons pillés
- `createdAt` : Date de création du compte
- `attack` : Attaque du joueur (Transient, non stocké)
- `currentOpponentDungeonAssignedAt` : Date d'assignation du donjon adverse actuel

**Relations :**
- 1 User possède 1 Dungeon (OneToOne)
- 1 User peut avoir plusieurs Combat (OneToMany)
- 1 User peut débloquer plusieurs Question (OneToMany via UserQuestion)
- 1 User a un Dungeon adverse assigné (ManyToOne)
- 1 User peut avoir plusieurs Achievement (OneToMany via UserAchievement)

---

### Question
Questions du jeu.

**Attributs :**
- `id` : Identifiant unique
- `externalId` : ID externe (unique)
- `questionText` : Texte de la question
- `correctAnswer` : Bonne réponse
- `badAnswer1/2/3` : Mauvaises réponses
- `category` : Catégorie (String)
- `difficulty` : Difficulté (enum)

**Relations :**
- Peut être débloquée par plusieurs User (via UserQuestion)
- Peut être dans plusieurs Dungeon (via DungeonQuestion)

---

### Boss
Boss à combattre.

**Attributs :**
- `id` : Identifiant unique
- `name` : Nom du boss
- `position` : Position (unique)
- `difficulty` : Difficulté (enum)
- `maxHp` : Points de vie du boss
- `categories` : Catégories de questions autorisées (stocké en String)
- `nbCategories` : Nombre de catégories
- `goldReward` : Récompense en gold
- `imagePath` : Chemin de l'image du boss
- `attack` : Points d'attaque du boss

**Relations :**
- 1 Boss peut être combattu plusieurs fois (OneToMany avec Combat)

---

### Dungeon
Donjon personnel de chaque joueur.

**Attributs :**
- `id` : Identifiant unique
- `userId` : Propriétaire du donjon (FK)
- `name` : Nom du donjon
- `cosmeticTheme` : Thème visuel (défaut: "default")
- `damageBoost` : Boost de dégâts (défaut: 0)

**Relations :**
- 1 Dungeon appartient à 1 User (OneToOne)
- 1 Dungeon contient plusieurs Question (OneToMany via DungeonQuestion)

---

### Combat
Historique des combats (PvE et PvP).

**Attributs :**
- `id` : Identifiant unique
- `userId` : Joueur attaquant (FK)
- `type` : Type de combat (enum: BOSS ou RAID)
- `bossId` : Boss combattu (si type=BOSS)
- `targetUserId` : Joueur défenseur (si type=RAID)
- `result` : Résultat (enum: VICTOIRE ou DEFAITE)
- `damageDealt` : Dégâts infligés total
- `hpLost` : HP perdus par l'attaquant
- `goldEarned` : Gold gagné
- `xpEarned` : XP gagné
- `timestamp` : Date et heure du combat

---

### Achievement
Succès débloquables en jeu.

**Attributs :**
- `id` : Identifiant unique
- `name` : Nom du succès
- `description` : Description
- `iconPath` : Chemin de l'icône
- `conditionType` : Type de condition (ex: BOSS_KILLS)
- `conditionValue` : Valeur requise

**Relations :**
- 1 Achievement peut être obtenu par plusieurs User (via UserAchievement)

---

##  Énumérations

### Difficulty
```java
public enum Difficulty {
    FACILE,
    MOYEN,
    DIFFICILE
}
```

### CombatType
```java
public enum CombatType {
    BOSS,
    RAID
}
```

### CombatResult
```java
public enum CombatResult {
    VICTOIRE,
    DEFAITE
}
```

### HelpLevel
```java
public enum HelpLevel {
    NO_HELP(3.0),      // Max dégâts (x3)
    FOUR_CHOICES(1.0), // Normal (x1)
    TWO_CHOICES(0.5);  // Min dégâts (x0.5)
    
    private final double damageMultiplier;
}
```

### Category
```java
public enum Category {
    MUSIQUE("musique"),
    CULTURE_GENERALE("culture_generale"),
    ART_LITTERATURE("art_litterature"),
    TV_CINEMA("tv_cinema"),
    ACTU_POLITIQUE("actu_politique"),
    SPORT("sport"),
    JEUX_VIDEOS("jeux_videos"),
    HISTOIRE("histoire"),
    GEOGRAPHIE("geographie"),
    SCIENCE("science"),
    GASTRONOMIE("gastronomie");
    // ...
}
```

---

## Cardinalités

| Relation | Type | Description |
|----------|------|-------------|
| User → Dungeon | 1:1 | Chaque user a exactement 1 donjon |
| User → Combat | 1:N | Un user peut avoir plusieurs combats |
| Boss → Combat | 1:N | Un boss peut être combattu plusieurs fois |
| User ↔ Question | N:N | Questions débloquées par le joueur (via UserQuestion) |
| Dungeon ↔ Question | N:N | Questions dans le donjon (via DungeonQuestion) |
| User ↔ Achievement | N:N | Succès obtenus par le joueur (via UserAchievement) |
| User → Dungeon (Opponent) | N:1 | Un user a un donjon adverse assigné |

---

## Contraintes métier

### User
- `username` doit être unique
- `password` length = 60 (BCrypt)

### Boss
- `position` unique
- `categories` stockées en String

### Dungeon
- `userId` unique (1 donjon par user)

### Combat
- `user_id` NOT NULL
- `type` NOT NULL
- `result` NOT NULL

### UserQuestion
- Unique contrainte sur `user_id` et `question_id`

### DungeonQuestion
- Unique contrainte sur `dungeon_id` et `question_id`
- Unique contrainte sur `dungeon_id` et `position`
