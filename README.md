# Automatisation du traitement de candidatures

Projet personnel d'apprentissage réalisé avec [Make](https://www.make.com), sans code.

Quand un candidat remplit un formulaire, il reçoit un accusé de réception. Selon son expérience, le responsable RH est prévenu ou le candidat reçoit une proposition de stage.

## Fonctionnement

```mermaid
flowchart LR
    A[Google Forms] --> B[Google Sheets]
    B --> C[Gmail : accusé de réception]
    C --> R{Routeur}
    R -->|Plus de 5 ans| D[Gmail : email au RH]
    R -->|Moins de 2 ans| E[Gmail : proposition de stage]
```

| Élément | Dans ce projet |
|---|---|
| Déclencheur | Nouvelle ligne dans Google Sheets, vérifiée toutes les 15 minutes si le scénario est actif |
| Données | Nom, prénom, email, années d'expérience |
| Conditions | Expérience `> 5` ou `< 2` |
| Actions | Envoi des emails avec Gmail |

## Choix de conception

- **L'accusé est placé avant le routeur** : tous les candidats le reçoivent, quelle que soit leur expérience.
- **Le formulaire n'accepte qu'un nombre** pour l'expérience, afin que les filtres puissent comparer les valeurs.
- **Un candidat ayant de 2 à 5 ans d'expérience** reçoit uniquement l'accusé.

## Tests

Tests faits à la main avec de fausses candidatures.

| Expérience | Accusé | Email au RH | Proposition de stage |
|---|---|---|---|
| 8 ans | Oui | Oui | Non |
| 2 ans (cas limite) | Oui | Non | Non |
| 1 an | Oui | Non | Oui |

## Problème rencontré

Pendant les tests, la proposition de stage n'arrivait pas. Les données d'entrée du scénario ont montré que Make relisait une ancienne candidature de 8 ans : le point de départ de la lecture avait été remis à la première ligne. Les filtres fonctionnaient correctement.

## Limites

- Le scénario a été testé manuellement et n'a pas été utilisé en production.
- Une adresse email mal saisie n'est pas détectée.
- Aucune alerte n'est prévue si un envoi échoue.

## Outils

Make, Google Forms, Google Sheets, Gmail

## Importer le scénario

Le fichier `blueprint.json` est l'export du scénario, sans données personnelles.

1. Créer un formulaire avec les questions Nom, Prénom, Email et Années d'expérience, puis l'associer à Google Sheets.
2. Dans Make, créer un scénario et choisir **Import blueprint** dans le menu à trois points.
3. Reconnecter Google Sheets et Gmail, puis sélectionner le tableur.
4. Remplacer `rh@example.com` par l'adresse du responsable RH.
