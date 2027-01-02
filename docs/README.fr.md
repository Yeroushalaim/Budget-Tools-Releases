<p align="center"><a href="../README.md">English</a> · <b>Français</b> · <a href="README.es.md">Español</a> · <a href="README.ca.md">Català</a></p>

<p align="center">
  <img src="images/logo.png" width="96" alt="Budget Tools">
</p>

<h1 align="center">Budget Tools</h1>

<p align="center"><b>Budget personnel pour Windows, au style Material Design</b><br>
<!-- version -->Version 1.5.0 « Fugger » stable<!-- /version --></p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-E70052?style=flat-square" alt="Windows 10 | 11">
  <img src="https://img.shields.io/badge/.NET-10-E70052?style=flat-square" alt=".NET 10">
  <img src="https://img.shields.io/badge/WPF-Material%20Design-E70052?style=flat-square" alt="WPF Material Design">
  <img src="https://img.shields.io/badge/langues-FR%20%7C%20EN%20%7C%20ES%20%7C%20CA-E70052?style=flat-square" alt="FR | EN | ES | CA">
  <img src="https://img.shields.io/badge/droits-sans%20administrateur-5A4C42?style=flat-square" alt="Sans droits administrateur">
</p>

---

## 💶 En un coup d'œil

Budget Tools réunit vos comptes bancaires, factures, abonnements, revenus, voyages et placements sur votre ordinateur Windows. Tout est dans un seul fichier chiffré, ouvert avec un mot de passe maître. Le **Tableau de bord** résume le mois en huit tuiles.

<img src="images/fr/dashboard.png" alt="Tableau de bord">

| Tuile | Ce qu'elle montre |
|---|---|
| Revenus mensuels · Charges mensuelles · Reste disponible par mois | Revenus réguliers, contrats et épargne, ramenés à un mois |
| Patrimoine total | Comptes, plus crypto-monnaies, métaux précieux et bourse si vous utilisez ces modules |
| Dépenses · Taux d'épargne | Dépenses du mois en cours comparées au prévu, et part épargnée |
| Prochaine échéance · Projet en cours | Prochain paiement à venir, et avancement de l'épargne pour un voyage ou un projet |

## 🎨 Apparence

<p>
  <img src="https://img.shields.io/badge/Orange-F16E22?style=for-the-badge" alt="Orange">
  <img src="https://img.shields.io/badge/Vert-44841A?style=for-the-badge" alt="Vert">
  <img src="https://img.shields.io/badge/Framboise-E70052?style=for-the-badge" alt="Framboise">
  <img src="https://img.shields.io/badge/Bleu-0B9CDA?style=for-the-badge" alt="Bleu">
</p>

- Quatre couleurs dominantes, avec un logo et une icône assortis à chacune.
- Thème clair, sombre ou automatique (celui de Windows).
- Français, anglais, espagnol et catalan.
- Menu latéral ou onglets en haut.

## 🧰 Fonctions

| Page | Ce qu'elle fait |
|---|---|
| **Comptes** | Comptes courants, épargne, cartes et PayPal, dans les principales devises ; virements, cartes liées (débit immédiat ou différé, achats en plusieurs mois), archivage |
| **Opérations** | Catégories, recherche, modification, suppression avec annulation, dépenses par catégorie, transferts entre comptes |
| **Import** | Relevés bancaires sans doublon, avec contrôle du solde et annulation d'un import |
| **Prévisionnel** | Budget prévu par catégorie, pour tous les mois ou un mois précis, comparé au réel |
| **Contrats et abonnements** | Échéances, préavis de résiliation, détection des prélèvements réguliers |
| **Revenus** | Plusieurs salaires et autres revenus, par personne |
| **Voyages, vacances et projets** | Postes prévus et réels, coût par jour et par personne, épargne mensuelle nécessaire |
| **Export Excel** | Classeur mis en forme, avec formules et graphiques Excel natifs |

- **Gestion à deux** (désactivée par défaut) : charges partagées réparties entre deux personnes.
- **Sauvegardes** : avant chaque import, chaque semaine et à la demande, avec copie dans un second dossier (clé USB, NAS, OneDrive).
- **Barre défilante** : vos cours, puis les cyberattaques contre les banques et les assurances, et jusqu'à 5 flux RSS ou Atom de votre choix.
- **Mises à jour** : manuelles ou automatiques, fichier vérifié par son empreinte SHA-256.

### 🧩 Modules

Installez seulement ceux dont vous avez besoin, depuis **Options › Modules**. Les modules de cours gardent un an d'historique, avec graphiques et alertes.

| Module | Contenu | Données |
|---|---|---|
| **Devises et taux** | Taux de change, avec saisie manuelle si besoin | BCE, sans clé |
| **Crypto-monnaies** | Portefeuilles, avoirs et liste de suivi | CoinGecko, sans clé |
| **Or et argent** | Lingots et pièces, valeur du métal ou prix de marché | XAUS, sans clé |
| **Bourse** | Indices, actions et portefeuille | Twelve Data, Alpha Vantage ou Finnhub, avec votre clé |
| **Forex** | Paires de devises, cours en direct, chandeliers | BCE sans clé ; OANDA ou Twelve Data en direct, avec votre clé |
| **Prêts et hypothèques** | Taux fixe, variable ou mixte, tableau complet, remboursement anticipé, graphique de l'Euribor | BCE, sans clé |
| **Impôts** | Estimation de l'impôt sur les salaires et les retraites en Espagne et en France, pistes pour payer moins, dates et liens officiels | Règles fournies, mises à jour à part |
| **Activité indépendante** | Factures et dépenses, modelos 303, 130, 115, 390, 180 et 347 en Espagne, micro-entrepreneur en France | Vos saisies et relevés |
| **Retraite et droits** | Dates de départ, pensions estimées, objectif d'épargne, 33 fiches et rappels, en France et en Espagne | Fiches fournies, mises à jour à part |

La page **Placements** réunit actions, crypto-monnaies, or et argent : valeur, gain, dividendes et part de chaque ligne.

Les modules Impôts, Activité indépendante et Retraite donnent des estimations, pas un conseil professionnel : vérifiez avant de déclarer ou de décider.

### 🏦 Relevés pris en charge

| Source | Format | État |
|---|---|---|
| CaixaBank (Espagne), compte | .xls, .xlsx, .csv | Vérifié sur un vrai relevé .xls |
| CaixaBank, carte VISA | Export de la banque | Vérifié sur un vrai relevé |
| Société Générale (France) | .xls | Vérifié sur un vrai relevé |
| PayPal | .csv | Vérifié sur un vrai relevé |
| Autres banques | OFX, QIF, CSV, Excel ou modèle fourni | OFX et QIF standards ; colonnes à vérifier pour CSV et Excel |

Les relevés CSV et Excel des autres banques passent par un assistant d'import. Une banque peut aussi être connectée avec votre propre clé Enable Banking, en lecture seule. Google Pay n'est pas pris en charge.

## 🔒 Sécurité de vos données

- Le fichier de données est chiffré en AES-256-GCM ; la clé est dérivée de votre mot de passe maître avec scrypt.
- **Le mot de passe maître ne peut pas être récupéré.** En cas de perte, les données et leurs sauvegardes ne peuvent plus être ouvertes : gardez-le en lieu sûr.
- Votre budget reste sur votre ordinateur : aucun compte à créer. L'outil va sur Internet seulement pour les taux, les cours, les actualités et les mises à jour.
- Verrouillage facultatif après une période d'inactivité. Les clés d'API sont enregistrées chiffrées avec vos données.

## 📦 Obtenir l'outil

Les versions stables sont sur la **[page de téléchargement](https://github.com/Yeroushalaim/Budget-Tools-Releases/releases/latest)** :

- **`Budget.Tools_vX.Y.Z_Setup.exe`** : installe l'outil dans Program Files, avec ses raccourcis. Désinstallation depuis Paramètres › Applications.
- **`Budget.Tools_vX.Y.Z.zip`** : version portable. Décompressez, puis lancez `Budget-Tools.exe`.

Aucune installation de .NET n'est nécessaire. Le programme n'est pas signé : au premier lancement, Windows peut afficher « Windows a protégé votre ordinateur » ; cliquez sur « Informations complémentaires », puis « Exécuter quand même ».

Les données sont dans `%LOCALAPPDATA%\Budget Tools` (fichier `budget.btdb`, chiffré).

## 📌 Captures

Tous les montants, comptes et cours affichés sont fictifs.

**Opérations**

<img src="images/fr/operations.png" alt="Opérations">

**Prévisionnel, thème clair**

<img src="images/fr/plan.png" alt="Prévisionnel, thème clair">

**Contrats**

<img src="images/fr/contracts.png" alt="Contrats">

**Placements**

<img src="images/fr/portfolio.png" alt="Placements">

**Graphique**

<img src="images/fr/chart.png" alt="Graphique">

## 🛠 Pour les développeurs

Le code source est dans un dépôt privé ; cette partie décrit son organisation.

| Dossier | Contenu |
|---|---|
| `src/BudgetTools.Core` | Cœur sans interface : chiffrement, base, imports, contrats, revenus, devises |
| `src/BudgetTools.Interface` | Interface commune (WPF, Material Design), reprise de Network Tools |
| `src/BudgetTools.App` | Application WPF et traductions |
| `src/Modules` | Modules téléchargeables |
| `tests/BudgetTools.Tests` | Tests automatiques, avec des exemples fictifs |
| `installeur` | Script Inno Setup de l'installateur |
| `.github/workflows` | Compilation automatique : traductions, tests, bibliothèques vulnérables, installateur, publication |

Tester et compiler sous Windows, avec le SDK .NET 10 :

```
dotnet test tests/BudgetTools.Tests -c Release
dotnet publish src/BudgetTools.App/BudgetTools.App.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o publie
```

## ⚖ Licence

Budget Tools est publié sous la **Licence v2** : tous droits réservés, gratuit pour tout usage non commercial (particuliers, associations, ONG), téléchargement uniquement depuis la source officielle (pas de redistribution), attribution obligatoire (« Budget Tools — Yerou »), sans modification ni revente sans accord écrit, et réserve contre la fouille de données et l'entraînement d'IA. L'outil est fourni « en l'état », sans garantie. Voir [LICENSE.fr.md](LICENSE.fr.md). Aussi en [English](../LICENSE) · [Español](LICENSE.es.md) · [Català](LICENSE.ca.md).

## 📚 Sources et licences

Budget Tools utilise ces services et données externes, dans le respect de leurs conditions :

- **Banque centrale européenne** : taux de référence de l'euro.
- **CoinGecko** : cours des crypto-monnaies (données fournies par CoinGecko).
- **XAUS** (xaus.com) : cours indicatifs de l'or et de l'argent.
- **OANDA**, **Twelve Data**, **Alpha Vantage**, **Finnhub** : bourse et Forex, avec votre propre clé.
- **Security Magazine**, **The Hacker News**, **SecurityWeek**, **ZATAZ** : titres de la barre d'actualités.
- Intégrés : **Material Design In XAML Toolkit**, **ClosedXML**, **ExcelDataReader**, **BouncyCastle**, **.NET** (MIT), **SQLite** (domaine public).

Liste complète : [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## ☕ Soutenir

<a href="https://buymeacoffee.com/Yerou"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=1A1A1A&labelColor=FFDD00&color=FFDD00" alt="Buy me a coffee"></a>
