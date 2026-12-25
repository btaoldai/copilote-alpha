# Légende des placeholders

Le skill est publié en version neutre : tout ce qui dépendait d'une personne ou d'un espace de travail précis est
remplacé par un repère à compléter (placeholder), entre doubles accolades. Avant d'installer le skill, remplacer chacun par sa valeur.

| Placeholder | Ce qu'il désigne | Exemple fictif |
|---|---|---|
| `{{OPERATOR}}` | Le prénom de la personne que le copilote sert : c'est à elle qu'il parle et d'elle qu'il attend les décisions | `Camille` |
| `{{CONTROL_DIR}}` | Le dossier de pilotage de l'espace de travail : il reçoit les journaux (`_logs/themes/`), les traces d'agents (`_logs/agents/`) et l'annuaire des Alpha (`ALPHAS.md`) | `00-pilotage` |
| `{{ROUTING_FILE}}` | Le fichier qui liste les projets de l'espace de travail, avec pour chacun un identifiant et un thème | `00-pilotage/PROJETS.md` |
| `{{TIMEZONE}}` | Le fuseau horaire de la personne, au format IANA : toutes les dates écrites par le skill sont dans ce fuseau | `Europe/Brussels` |
| `{{LOCKED_FILES}}` | La liste des fichiers qu'une exécution sans surveillance ne modifie jamais : elle propose un diff | `root CLAUDE.md, the routing file, templates/` |
| `{{HOUSE_RULES}}` | Les règles maison qui valent pour tout livrable, en une phrase ; écrire `none` s'il n'y en a pas | `load the trade skill named by the lot; contact details only on request` |

Si vous n'avez encore ni dossier de pilotage ni liste de projets, créez un dossier vide et un fichier vide, et donnez leurs chemins : le skill les remplit au fur et à mesure.

## Remplacer en une passe

Dossier de départ : la racine de ce dépôt. Adapter les six valeurs, puis lancer la commande.

```bash
# Remplace les six placeholders dans les fichiers du skill (attendu : aucune sortie)
find copilote-session -type f -name '*.md' -exec sed -i \
  -e 's/{{OPERATOR}}/Camille/g' \
  -e 's#{{CONTROL_DIR}}#00-pilotage#g' \
  -e 's#{{ROUTING_FILE}}#00-pilotage/PROJETS.md#g' \
  -e 's#{{TIMEZONE}}#Europe/Brussels#g' \
  -e 's#{{LOCKED_FILES}}#root CLAUDE.md, the routing file#g' \
  -e 's#{{HOUSE_RULES}}#none#g' {} +

# Vérification (attendu : 0)
grep -r '{{' copilote-session | wc -l
```

Commande écrite pour GNU sed (Linux, WSL). Sous macOS, remplacer « sed -i » par « sed -i '' ». Éviter « # », « & » et « \ » dans les valeurs.

Aucune valeur réelle ne figure dans ce fichier : les exemples sont inventés.
