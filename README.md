# SenCrédit

**Simulateur du cycle de vie d'un prêt bancaire dans l'UEMOA**, de la demande de crédit jusqu'à la clôture ou au passage en perte.

SenCrédit reproduit ce qui se passe à l'intérieur d'une banque entre « votre prêt est accordé » et la dernière échéance : analyse, décision, décaissement, intérêts courus, impayés, recouvrement, classement des créances et provisions. Tout tourne sur une **horloge simulée** et chaque mouvement d'argent passe par un **grand livre en partie double**.

> Projet d'apprentissage et vitrine technique, dans la continuité de [SenWallet](https://github.com/saifcores/SenWallet).
> Ce n'est pas un logiciel bancaire de production.

---

## Fonctionnalités

- **Origination** : simulation de prêt, demande, pièces justificatives, KYC simulé
- **Analyse et décision** : ratio d'endettement, règles d'éligibilité, score A à D, matrice de délégation, principe des quatre yeux
- **Offre et contrat** : calcul du TEG, contrôle du taux d'usure (paramétrable)
- **Servicing** : échéanciers (annuités constantes, amortissement constant, in fine), paiements, remboursement anticipé, restructuration
- **Recouvrement** : jours de retard (DPD), pénalités, actions par tranche de retard
- **Risque** : classement des créances, provisions, passage en perte
- **Comptabilité** : écritures en partie double, balance rejouable à n'importe quelle date simulée
- **Simulation** : batch de fin de journée (EOD), profils d'emprunteurs, portefeuilles de milliers de prêts

## Cycle de vie d'un prêt

```
ACTIVE ──DPD ≥ 1──▶ IN_ARREARS ──DPD ≥ 90──▶ NON_PERFORMING ──▶ LITIGATION ──▶ WRITTEN_OFF
  │  ◀──arriérés réglés──┘                          │
  │  ◀──────────── régularisation complète ─────────┘
  ▼
PAID_OFF ──mainlevée──▶ CLOSED
```

## Stack

| Couche          | Choix                                     |
| --------------- | ----------------------------------------- |
| Langage         | Java 21, Spring Boot 3                    |
| Architecture    | Monolithe modulaire DDD (Spring Modulith) |
| Base de données | PostgreSQL 16, Flyway                     |
| Événements      | Outbox transactionnelle                   |
| Batch           | Spring Batch                              |
| Sécurité        | Spring Security, JWT (Keycloak en local)  |
| Observabilité   | Micrometer, Prometheus, Grafana           |
| Tests           | JUnit 5, jqwik, Testcontainers, ArchUnit  |

## Démarrage rapide

Prérequis : Docker et Docker Compose, Java 21.

```bash
git clone https://github.com/saifcores/SenCredit.git
cd SenCredit
docker compose up -d
./mvnw spring-boot:run
```

- API : http://localhost:8080/api/v1
- Swagger UI : http://localhost:8080/swagger-ui.html
- Grafana : http://localhost:3000

## Exemple : simuler un portefeuille

```bash
# 1. Créer une simulation
curl -X POST localhost:8080/api/v1/sim/simulations \
  -H "Content-Type: application/json" \
  -d '{"startDate": "2026-01-01", "seed": 42}'

# 2. Générer 1 000 prêts
curl -X POST localhost:8080/api/v1/sim/simulations/{id}/portfolio \
  -H "Content-Type: application/json" \
  -d '{"count": 1000, "product": "CONSO_SALARIE"}'

# 3. Avancer de 30 jours (30 batchs de fin de journée)
curl -X POST "localhost:8080/api/v1/sim/simulations/{id}/advance?days=30"

# 4. Consulter le portefeuille
curl "localhost:8080/api/v1/reports/portfolio?date=2026-01-31"
```

## Structure du projet

```
sencredit/
├── product/        produits et paramétrage
├── customer/       clients et KYC
├── origination/    demandes de crédit
├── underwriting/   analyse, score, décision
├── contract/       offres, TEG, contrats
├── collateral/     garanties
├── servicing/      comptes de prêt, échéanciers, paiements
├── collections/    recouvrement
├── risk/           classement et provisions
├── simulation/     horloge, batch EOD, scénarios
└── reporting/      indicateurs (lecture seule)
shared-kernel/      Money, LoanId, SimulatedDate, DomainEvent
ledger/             grand livre en partie double (partagé avec SenWallet)
```

## Principes de conception

- **Montants en XOF entiers** : aucun nombre flottant pour l'argent.
- **Ledger immuable** : une erreur se corrige par contre-passation, jamais par modification.
- **Déterminisme** : même graine, même balance au franc près.
- **Idempotence** : rejouer un batch ou une requête ne crée aucune écriture en double.
- **Seuils réglementaires paramétrables** : taux d'usure, classement et provisions ne sont pas codés en dur.

## Roadmap

- [ ] Phase 1 : MVP crédit conso salarié (demande → décaissement → remboursement)
- [ ] Phase 2 : impayés, recouvrement, classement, provisions
- [ ] Phase 3 : remboursement anticipé, restructuration, garanties, comité
- [ ] Phase 4 : prêt PME avec différé, crédit de groupe type SFD, scénarios de crise

## Avertissement

Les règles de calcul et les seuils sont simplifiés à des fins pédagogiques. Ils ne constituent ni un conseil financier ni une référence réglementaire BCEAO.

## Auteur

**Saifoulaye Diallo** (SaifCores), ingénieur backend et fintech, Dakar.

## Contribuer

Les modalités sont dans [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

[MIT](LICENSE)
