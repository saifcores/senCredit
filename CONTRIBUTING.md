# Contribuer à SenCrédit

Merci de l'intérêt porté au projet. SenCrédit est un simulateur pédagogique
du cycle de vie d'un prêt dans l'UEMOA. Ce n'est pas un logiciel bancaire
de production. Les contributions sont examinées par le mainteneur,
Saifoulaye Diallo (SaifCores).

En proposant une contribution, vous confirmez avoir le droit de soumettre
le contenu proposé. Le mainteneur peut l'intégrer au dépôt selon les termes
de la [licence MIT](LICENSE).

## Avant de commencer

1. Lire le [README](README.md) : périmètre, cycle de vie d'un prêt et
   principes de conception.
2. Chercher si une issue décrit déjà le même sujet.
3. Ouvrir une issue avant une modification large : nouveau module,
   changement du modèle de données, règle de calcul ou seuil réglementaire.

Les règles de calcul et les seuils sont simplifiés à des fins pédagogiques.
Une contribution ne doit pas les présenter comme un conseil financier ni
comme une référence réglementaire BCEAO.

## Principes non négociables

- **Montants en XOF entiers.** Aucun nombre flottant pour l'argent.
- **Grand livre immuable.** Une erreur se corrige par contre-passation,
  jamais par modification d'une écriture existante.
- **Déterminisme.** Même graine, même balance au franc près.
- **Idempotence.** Rejouer un batch ou une requête ne crée aucune écriture
  en double.
- **Seuils paramétrables.** Taux d'usure, classement des créances et
  provisions ne sont pas codés en dur.
- **Horloge simulée.** La date métier vient de la simulation, pas de
  l'horloge système.

## Proposer un changement

1. Créer une branche à partir de la branche principale :
   `type/sujet-court`. Types usuels : `feat`, `fix`, `docs`, `test`,
   `refactor`.
2. Limiter la pull request à un seul sujet.
3. Ajouter ou mettre à jour les tests dès que la suite existe
   (JUnit 5, jqwik, Testcontainers, ArchUnit).
4. Mettre à jour la documentation si le comportement visible, l'installation
   ou une règle métier change.

### Contrôles avant la revue

- Les noms de classes, méthodes et variables expliquent leur rôle.
- Les règles financières restent dans des composants métier testables.
- Le diff ne contient ni secret, ni fichier `.env`, ni donnée personnelle.
- Les jeux de données et les profils d'emprunteurs restent synthétiques.
- Les dépendances entre modules respectent le découpage décrit dans le
  README. Le grand livre n'est pas contourné pour un mouvement d'argent.

## Environnement local

Prérequis : Java 21, Docker et Docker Compose. Le démarrage est décrit
dans le README :

```bash
docker compose up -d
./mvnw spring-boot:run
```

Lorsque la suite de tests est en place :

```bash
./mvnw verify
```

Ne jamais committer de secret. Partir d'un fichier d'exemple lorsqu'il
existe.

## Revue

Le mainteneur relit chaque proposition. Une pull request peut être
demandée en modification, réduite ou refusée si elle sort du périmètre
pédagogique du projet.
