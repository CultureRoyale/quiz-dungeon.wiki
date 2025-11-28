# MCD - QuizRoyal

## Diagramme
```mermaid
erDiagram
    USER ||--|| DUNGEON : "possède"
    USER ||--o{ COMBAT : "participe"
    USER }o--o{ QUESTION : "débloque"
    DUNGEON }o--o{ QUESTION : "contient"
    BOSS ||--o{ COMBAT : "est_combattu"
    
    USER {
        Long id PK
        String username UK
        String password
        int level
        int xp
        int maxHp
        int currentHp
        int gold
        LocalDateTime createdAt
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
    }
    
    DUNGEON {
        Long id PK
        Long userId FK
        String name
        String cosmeticTheme "TIKI-CHRISTMAS-SPOOKY-..."
        int maxHP "20 x NB de questions"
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
```

## Entités

### User
Représente un joueur inscrit dans le jeu.

**Attributs :**
- `id` : Identifiant unique
- `username` : Nom d'utilisateur (unique)
- `password` : Mot de passe hashé (BCrypt)
- `level` : Niveau du joueur (commence à 1)
- `xp` : Points d'expérience actuels
- `maxHp` : Points de vie maximum (100 + level * 10)
- `currentHp` : Points de vie actuels
- `gold` : Monnaie du jeu

**Relations :**
- 1 User possède 1 Dungeon (OneToOne)
- 1 User peut avoir plusieurs Combat (OneToMany)
- 1 User peut débloquer plusieurs Question (ManyToMany via UserQuestion)

---

### Question
Questions importées depuis l'API QuizzAPI.

**Attributs :**
- `id` : Identifiant unique
- `externalId` : ID de l'API QuizzAPI (unique)
- `questionText` : Texte de la question
- `correctAnswer` : Bonne réponse
- `badAnswer1/2/3` : Mauvaises réponses
- `category` : Catégorie (musique, sport, science, etc.)
- `difficulty` : Difficulté (enum)

**Relations :**
- Peut être débloquée par plusieurs User (ManyToMany)
- Peut être dans plusieurs Dungeon (ManyToMany)

---

### Boss
Boss à combattre sur la roadmap.

**Attributs :**
- `id` : Identifiant unique
- `name` : Nom du boss
- `position` : Position sur la roadmap (1-9, unique)
- `difficulty` : Difficulté (enum)
- `maxHp` : Points de vie du boss
- `categories` : Catégories de questions autorisées
- `nbCategories` : Nombre de catégories (3, 6 ou 9)
- `goldReward` : Récompense en gold

**Relations :**
- 1 Boss peut être combattu plusieurs fois (OneToMany avec Combat)

---

### Dungeon
Donjon personnel de chaque joueur.

**Attributs :**
- `id` : Identifiant unique
- `userId` : Propriétaire du donjon (FK unique)
- `name` : Nom personnalisable
- `maxHP` : Vie du donjon selon le nombre de question * 20
- `cosmeticTheme` : Thème visuel acheté
- `damageBoost` : Boost de dégâts en % (achetable)

**Relations :**
- 1 Dungeon appartient à 1 User (OneToOne)
- 1 Dungeon contient jusqu'à 20 Question (ManyToMany via DungeonQuestion)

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
- `goldEarned` : Gold gagné/perdu
- `xpEarned` : XP gagné
- `timestamp` : Date et heure du combat

---

## 🎯 Énumérations

### Difficulty
```java
public enum Difficulty {
    FACILE,    // Questions simples, Boss 1-3
    MOYEN,     // Questions moyennes, Boss 4-6
    DIFFICILE  // Questions difficiles, Boss 7-9
}
```

### CombatType
```java
public enum CombatType {
    BOSS,  // Combat contre un boss de la roadmap
    RAID   // Attaque du donjon d'un autre joueur
}
```

### CombatResult
```java
public enum CombatResult {
    VICTOIRE,  // Combat gagné
    DEFAITE    // Combat perdu
}
```

### HelpLevel (non stocké en BDD)
```java
public enum HelpLevel {
    SANS_INDICE(10.0, 2.5),           // Max dégâts, min risque
    TROIS_SUR_QUATRE(5.0, 5.0),       // Équilibré
    TOUTES_REPONSES(2.5, 10.0);       // Min dégâts, max risque
    
    private final double damageDealt;
    private final double damageTaken;
}
```

---

## Cardinalités

| Relation | Type | Description |
|----------|------|-------------|
| User → Dungeon | 1:1 | Chaque user a exactement 1 donjon |
| User → Combat | 1:N | Un user peut avoir plusieurs combats |
| Boss → Combat | 1:N | Un boss peut être combattu plusieurs fois |
| User ↔ Question | N:N | Questions débloquées par le joueur |
| Dungeon ↔ Question | N:N | Questions dans le donjon (max 20) |

---

## Contraintes métier

### User
- `username` doit être unique
- `currentHp` ≤ `maxHp`
- `level` > 0
- `gold` ≥ 0

### Boss
- `position` unique entre 1 et 9
- `nbCategories` ∈ {3, 6, 9}

### Dungeon
- `userId` unique (1 donjon par user)
- Maximum 20 questions par donjon

### Combat
- Si `type = BOSS` alors `bossId` NOT NULL
- Si `type = RAID` alors `targetUserId` NOT NULL

---

## 📈 Statistiques estimées

- **Users** : ~10-50 pour la démo
- **Questions** : ~560 (importées de l'API)
- **Boss** : 9 (créés au démarrage)

---

[← Retour à l'accueil](Home) | [Architecture →](Architecture)