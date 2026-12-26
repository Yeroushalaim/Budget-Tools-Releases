# Budget Tools : bibliothèques et sources tierces

Licences relevées dans les métadonnées officielles des paquets NuGet (déclaration de licence du paquet), le 11/12/2026.

| Composant | Usage | Licence | Titulaire | Projet |
|---|---|---|---|---|
| MaterialDesignThemes, MaterialDesignColors | Thème de l'interface | MIT | MaterialDesignInXAML | https://github.com/MaterialDesignInXAML/MaterialDesignInXamlToolkit |
| Microsoft.Xaml.Behaviors.Wpf | Dépendance du thème | MIT | Microsoft Corporation | https://github.com/Microsoft/XamlBehaviorsWpf |
| Microsoft.Data.Sqlite | Base de données | MIT | Microsoft Corporation | https://docs.microsoft.com/dotnet/standard/data/sqlite/ |
| SQLitePCLRaw (core, e_sqlite3) | Moteur SQLite natif | Apache-2.0 | SourceGear, LLC | https://github.com/ericsink/SQLitePCL.raw |
| SQLite | Moteur de base de données | Domaine public | — | https://www.sqlite.org/copyright.html |
| BouncyCastle.Cryptography | Dérivation de clé scrypt | MIT | Legion of the Bouncy Castle Inc. | https://www.bouncycastle.org/ |
| System.Windows.Forms (.NET) | Icône de la zone de notification | MIT | Microsoft Corporation | https://github.com/dotnet/winforms |
| ExcelDataReader | Lecture des relevés .xls et .xlsx | MIT | ExcelDataReader | https://github.com/ExcelDataReader/ExcelDataReader |
| ClosedXML, ClosedXML.Parser | Écriture des classeurs Excel | MIT | ClosedXML | https://github.com/ClosedXML/ClosedXML |
| DocumentFormat.OpenXml (Open XML SDK) | Graphiques Excel | MIT | Microsoft Corporation | https://github.com/dotnet/Open-XML-SDK |
| SixLabors.Fonts | Dépendance de ClosedXML (mesure du texte) | Apache-2.0 | Six Labors | https://github.com/SixLabors/Fonts |
| ExcelNumberFormat | Dépendance de ClosedXML | MIT | — | https://github.com/andersnm/ExcelNumberFormat |
| RBush | Dépendance de ClosedXML | MIT | — | https://github.com/viceroypenguin/RBush |

## Sources de données

| Source | Usage | Conditions |
|---|---|---|
| Banque centrale européenne (BCE), taux de référence de l'euro (`eurofxref-daily.xml`) | Taux de change quotidiens | Réutilisation autorisée avec mention de la source. Une requête par jour au plus, au démarrage. |
| CoinGecko, API publique (https://www.coingecko.com/) | Cours, historique et données de marché des crypto-monnaies en euros | Mention « données fournies par CoinGecko » affichée dans l'outil. Au démarrage, à la demande, et pendant l'affichage de la page, de la barre défilante ou avec une alerte. |
| XAUS (https://xaus.com/) | Cours et historique de l'or et de l'argent (module Or et argent) | Sans clé ; cours indicatifs ; mention de la source xaus.com. |
| OANDA, API v20 (https://developer.oanda.com/) | Forex en direct : achat, vente (module Forex) | Jeton d'API personnel de l'utilisateur ; conditions d'OANDA applicables à son compte. |
| Twelve Data (https://twelvedata.com/) | Bourse et Forex en direct (modules Bourse et Forex) | Clé d'API personnelle ; offre gratuite pour un usage personnel. |
| Alpha Vantage (https://www.alphavantage.co/) | Bourse (module Bourse) | Clé d'API personnelle ; offre gratuite limitée à 25 requêtes par jour. |
| Finnhub (https://finnhub.io/) | Bourse (module Bourse) | Clé d'API personnelle ; offre gratuite pour un usage personnel. |
| Security Magazine, The Hacker News, SecurityWeek, ZATAZ (en français seulement) (flux RSS publics) | Barre d'actualités : cyberattaques contre les banques et les assurances | Contenus de leurs éditeurs. Seuls le titre, la date, la source et le lien vers l'article sont affichés ; les titres retenus sont gardés 30 jours sur le PC de l'utilisateur, rien n'est redistribué. Une lecture par heure au plus, désactivable. |

Aucune clé n'est fournie avec Budget Tools.

Les textes complets des licences MIT et Apache-2.0 sont disponibles sur https://opensource.org/license/mit et https://www.apache.org/licenses/LICENSE-2.0.
