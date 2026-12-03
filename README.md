# Suivi PEJEVA — Outil de pilotage de l'animation volontaire (BAFA/BAFD)

Outil de suivi de projet conçu sur mesure pour la mission CEPJ du pôle PEJEVA (DRAJES Auvergne-Rhône-Alpes), structuré sur la **fiche action** « Animation volontaire » (horizon 3 ans) : objectifs métier, 3 objectifs généraux, priorités annuelles, indicateurs, calendrier et partenaires.

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | **Application web complète** (un seul fichier, aucune installation, aucune dépendance, aucune donnée envoyée sur Internet) |
| `classeur/Suivi_PEJEVA_Animation_volontaire.xlsx` | **Classeur tableur** miroir de l'application, pour vos échanges avec les SDJES, la DJEPVA et les partenaires |
| `data/seed.json` | Jeu de données initial structuré (fiche action + référentiels), réutilisable dans d'autres outils |
| `docs/guide_utilisation.md` | Guide d'utilisation détaillé et méthodologie de pilotage |

## Démarrage en 30 secondes

1. Téléchargez `index.html` sur votre poste (ou votre espace réseau sécurisé).
2. Ouvrez-le par double-clic dans votre navigateur (Firefox, Edge ou Chrome).
3. C'est tout : vos saisies sont enregistrées automatiquement dans le navigateur (stockage local du poste).

> Recommandation : utilisez toujours le même navigateur et le même poste. Exportez une **sauvegarde JSON** chaque semaine (Tableau de bord → Gestion des données). Le stockage local est rattaché à l'emplacement du fichier : si vous déplacez ou renommez le fichier, refaites un import de votre dernière sauvegarde.

## Rubriques de l'application

- **Tableau de bord** — compteurs, avancement par objectif général, prochaines échéances (retards signalés), derniers éléments de veille et de presse, gestion des sauvegardes.
- **Feuille de route** — la fiche action intégrale en lecture : objectif métier, priorités annuelles, description, objectifs généraux/spécifiques, modalités, calendrier, cadre réglementaire, moyens, équipe. Imprimable.
- **Suivi des actions** — 11 actions pré-chargées couvrant les 3 objectifs généraux (contrôles, habilitations, jurys, doctrine, réseau SDJES, OF, mutualisation, observation, VSS, accessibilité, diagnostic territorial). Ajout, modification, filtres, recherche, avancement en %.
- **Indicateurs** — 14 indicateurs répartis en **Activité / Qualité / Résultats / Impact**, conformément à la fiche action. Les indicateurs de performance **DJEPVA** sont marqués d'un badge rouge (mise en gras demandée dans la fiche). Valeur cible et valeur constatée à alimenter.
- **Réseau & partenaires** — annuaire structuré : internes (DRAJES, SDJES, IJS, JEPEVA), institutionnels (DJEPVA, rectorat, CAF), externes (OF, éducation populaire, ACM) et partenaires **à construire** (VSS/santé mentale, recherche/ESR, collectivités).
- **Veille juridique, réglementaire et administrative** — 8 textes de référence déjà analysés avec lien source, résumé et **impact sur la mission**, plus un statut de traitement (À analyser / En analyse / À diffuser / Intégré) ; un compteur rouge dans le menu signale ce qui reste à traiter.
- **Revue de presse hebdomadaire** — saisie d'articles avec **semaine ISO calculée automatiquement** à partir de la date, média, thème et commentaire. 2 articles réels pré-chargés en exemple.
- **Ressources** — centre de ressources : textes, kit SELMA, extranet jeunesse, sources de veille spécialisée.

Chaque rubrique dispose d'un **export CSV** (format français, ouvrable dans Excel/LibreOffice), et l'ensemble des données s'exporte en **JSON**.

## Fiabilité des contenus juridiques (rôle d'expertise PTP)

Les éléments de veille pré-chargés ont été vérifiés à la construction de l'outil :
- Décret n° 2015-872 du 15 juillet 2015 (CASF, art. D.432-1 et s.) — [Légifrance](https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000030902766)
- Arrêté du 15 juillet 2015 modifié (référentiels BAFA/BAFD, cahier des charges des OF) — [Légifrance](https://www.legifrance.gouv.fr/loda/id/JORFTEXT000030902804)
- Décret du 14 octobre 2022 : accès BAFA **dès 16 ans**
- Arrêté du 21 décembre 2023 : module **VSS obligatoire** dans le BAFA
- Arrêté du 30 novembre 2023 (JO du 28 février 2024) : mise à jour du référentiel BAFA et du cahier des charges des OF
- Loi n° 2022-140 du 7 février 2022 (protection des enfants, honorabilité, FoKoS)
- Kit **SELMA** (Miprof/DJEPVA) de formation VSS en ACM

Précaution d'usage : avant toute diffusion au réseau, vérifiez la version consolidée en vigueur sur Légifrance et les dernières instructions DJEPVA (BO Éducation nationale). La rubrique veille est conçue pour tracer cette vérification (statut « Intégré » seulement après contrôle).

## Confidentialité

Aucune donnée ne quitte le poste : l'application ne contient ni serveur, ni traceur, ni lien sortant autre que ceux que vous ouvrez volontairement. Elle peut donc contenir des données nominatives (annuaire, situations individuelles) sans exposition — mais le poste lui-même doit être protégé (verrouillage, sauvegarde). Ne stockez pas de données de signalement VSS nominatives dans l'outil : celui-ci suit les *projets et dispositifs*, pas les situations individuelles.
