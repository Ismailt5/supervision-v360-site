# Découvrir la supervision V360

Site pédagogique d'une seule page pour présenter le service de supervision V360 (Orange Business) à quelqu'un qui n'y connaît rien ou presque. Il retranscrit la journée d'immersion du 1er décembre 2026.

## Contenu

1. **Le grand schéma** : tous les équipements, du client au cœur du réseau (cuivre en haut, fibre en bas, équipes de supervision et énergie en dessous).
2. **Les équipes** : qui surveille quoi.
3. **L'accès** : intérieur d'un DSLAM / OLT (châssis Nokia et Huawei), pannes à provoquer, défaut en dégradé, redondances, technologies d'accès.
4. **La transmission** : un câble, plusieurs services, puis WDM, SDH, châssis ADR155C, équipement WDM Huawei, topologie SDH fictive.
5. **L'énergie** : électricité, météo, alimentation.
6. **Simulation** : une coupure de fibre en 12 étapes (BEM, BOBBY, MAESTRO simulés).
7. **Les outils** : animation du robot MAESTRO et fiches des outils.
8. **Les alarmes** : glossaire avec recherche.
9. **Le BOA** : relation avec les équipes de supervision, exemple Transfix 2048.

## Utilisation

Aucune installation : tout est dans `index.html` (HTML, CSS et JavaScript, sans dépendance, hors police Google Fonts).

```bash
# ouvrir directement le fichier
xdg-open index.html     # Linux
open index.html         # macOS
start index.html        # Windows

# ou via un petit serveur local
python3 -m http.server 8000
```

## Confidentialité

- Les schémas sont des représentations logiques simplifiées, pas la topologie exacte du réseau Orange.
- Tous les exemples et toutes les simulations sont fictifs (équipements « A, B, C », alarmes d'exemple).
- Aucune adresse IP, aucun nom de site, aucune donnée client, aucun identifiant ni capture d'écran interne.
- Les écrans simulés ne sont pas les applications Orange.
- Les descriptions sont pédagogiques, pas des procédures officielles.
- Les points non confirmés sont signalés « à confirmer » dans le site.

**Ne pas rendre ce dépôt public ni le déployer publiquement sans validation explicite.**

## Auteur

Ismail Yacoub, apprenti ingénieur ECE, technicien Back Office Accès chez Orange Business.
Sailan Sivakamour, apprenti BUT réseaux et télécommunications, technicien Back Office Accès chez Orange Business.
