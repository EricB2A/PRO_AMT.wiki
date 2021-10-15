# Gitflow
## Trunk-based development
Ce répertoire est basé sur la technique de gestion de versionning git `trunk-based development`, que nous avons adapté afin d'être au plus proche de nos besoins.

Le trunk-based development en quelques points : 
- Merges fréquents sur branche principale `main`
- Utilisation de `branches` de quelques commits, **d'une durée de vie de quelques jours**, **supprimés après merges**
- Les tests d'intégration sont mis en place en même temps que le developpement
- Utilisation de `tag` pour les releases

Forces :
- Développement rapide
- Intégration continue 
- Facilite la friction du code
- Pas "mon code", mais "notre code" 

Faiblesses : 
- Peu de contrôle d'accès (sauf si pull-requests.. mais flemme)
- Nécessite de se faire confiance, demande une bonne communication dans son ensemble

## Exemple de contribution 
Voici un exemple factice de Stéfan, développeur souhaitant contribuer au git : 
- Stéfan veut coder une fonctionnalité de la story n°7. Il créé donc l'issue détaillant le travail à effectuer. Le format de titre de l'issue est le suivant : "Story 00X : Descriptif de l'issue"
- Stéfan créé une branche temporaire à partir de main.
- Stéfan code la story n°7, qu'il commit sur sa branche nouvellement créée.
- Stéfan ajoute les tests nécessaire à l'intégration continue de son code.
- Une fois terminé, Stéfan merge sur main sa branche, en faisant attention à ce que cette dernière passe les tests.
    - Dans le message du merge il référence l'issue en question
- Stéfan ferme l'issue et supprime sa branche temporaire.
- S'il s'agit d'une relase, Stéfan ajoute un `tag` release.

## Tags 
Nous utilisons les `tags` pour nommer les release et nous y retrouver plus facilement.
1 `tag` = 1 `release` = 1 fin de sprint.

### Commandes utiles
- `git tag` : liste les tags
- `git tag v1.4-lw` : créé un tag simple
- `git tag -a v1.4 -m "my version 1.4"` : créé un tag annoté
- `git push origin v1.` : push le tag. ne se fait pas automatiquement quand on push un commit

## Références
- [Atlassian](https://www.atlassian.com/continuous-delivery/continuous-integration/trunk-based-development)
- [Why I love Trunk Based Development (or pushing straight to master)](https://medium.com/@mattia.battiston/why-i-love-trunk-based-development-641fcf0b94a0)
