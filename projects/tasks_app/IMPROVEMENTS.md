# TaskFlow - Améliorations v16

## 🕐 Nouvelles colonnes horaires

### Colonnes ajoutées à la table `Tasks`
```
| Colonne      | Type  | Description           | Exemple |
|--------------|-------|----------------------|----------|
| heureDebut   | Text  | Heure de début (HH:MM) | "09:30" |
| heureFin     | Text  | Heure de fin (HH:MM)   | "11:45" |
```

### Affichage
- **Kanban** : visible dans le panel d'édition (section temps)
- **Calendar** : affichage en vue semaine/jour avec créneau horaire
- Éditable : les horaires se synchronisent avec Grist en temps réel

---

## 🏷️ Types de tâches dynamiques

### Nouvelle table `TypeConfig`
```
| Colonne  | Type   | Description              |
|----------|--------|-------------------------|
| id       | Int    | ID (auto)                |
| nom      | Text   | Nom du type (ex: Tâche) |
| icone    | Text   | Emoji/icône (ex: ✓)     |
| couleur  | Text   | Couleur (#hex)           |
| actif    | Bool   | Activé/désactivé         |
```

### Types de base (seed data)
- **Tâche** (✓, #3b82f6)
- **Jalon** (◆, #ef4444)
- **Réunion** (📅, #f59e0b)
- **Bug** (🐛, #ec4899) [nouveau]
- **Documentation** (📝, #8b5cf6) [nouveau]

### Gestion des types
- Bouton "⚙️ Gérer les types" dans le header
- Modal CRUD : ajouter, modifier, supprimer
- Types actifs s'affichent dans les sélecteurs
- Suppression : migration des anciennes tâches vers "Sans type"

---

## 📋 Implémentation détaillée

### Kanban : Section "Horaires"
```html
<div class="time-section">
  <label>Début</label>
  <input type="time" id="heureDebut" />
  <label>Fin</label>
  <input type="time" id="heureFin" />
</div>
```

### Calendar : Vue Semaine avec créneau
```
    Lun 3    Mar 4    Mer 5
09:00 ┌─────────┐
      │ Réunion │
10:00 │ 09:00-11:00
      └─────────┘
11:00
12:00 ┌─────────┐
      │ Déj.    │
```

### Validation
- Heure au format HH:MM (00:00 à 23:59)
- heureFin >= heureDebut (si tous deux renseignés)
- Optionnel (null = sur toute la journée)

---

## 🔄 Synchronisation

- Changement horaire Kanban → Grist → Calendar (auto)
- Changement type Kanban → Grist → Icône/couleur partout
- Suppression type → les tâches gardent la valeur historique

---

## ✅ Checklist d'implémentation

- [ ] Ajouter colonnes `heureDebut`, `heureFin` au schéma
- [ ] Créer table `TypeConfig` + seed data
- [ ] Kanban : affichage/édition des horaires
- [ ] Kanban : sélecteur de type dynamique
- [ ] Calendar : affichage des horaires en vue semaine
- [ ] Modal de gestion des types (CRUD)
- [ ] Validation des heures
- [ ] Tests multi-widgets
