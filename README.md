<p align="center"><b>English</b> · <a href="docs/README.fr.md">Français</a> · <a href="docs/README.es.md">Español</a> · <a href="docs/README.ca.md">Català</a></p>

<p align="center">
  <img src="docs/images/logo.png" width="96" alt="Budget Tools">
</p>

<h1 align="center">Budget Tools</h1>

<p align="center"><b>Personal budget for Windows, in Material Design style</b><br>
<!-- version -->Version 1.5.0 "Fugger" stable<!-- /version --></p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-E70052?style=flat-square" alt="Windows 10 | 11">
  <img src="https://img.shields.io/badge/.NET-10-E70052?style=flat-square" alt=".NET 10">
  <img src="https://img.shields.io/badge/WPF-Material%20Design-E70052?style=flat-square" alt="WPF Material Design">
  <img src="https://img.shields.io/badge/languages-FR%20%7C%20EN%20%7C%20ES%20%7C%20CA-E70052?style=flat-square" alt="FR | EN | ES | CA">
  <img src="https://img.shields.io/badge/rights-no%20administrator-5A4C42?style=flat-square" alt="No administrator rights">
</p>

---

## 💶 At a glance

Budget Tools brings your bank accounts, bills, subscriptions, income, trips and investments together on your Windows computer. Everything is in one encrypted file, opened with a master password. The **Dashboard** sums up the month in eight tiles.

<img src="docs/images/en/dashboard.png" alt="Dashboard">

| Tile | What it shows |
|---|---|
| Monthly income · Monthly expenses · Remaining per month | Regular income, contracts and savings, brought back to one month |
| Total net worth | Accounts, plus cryptocurrencies, precious metals and stocks if you use these modules |
| Expenses · Savings rate | Spending of the current month compared with the plan, and the share saved |
| Next due date · Current project | Next payment to come, and progress of the savings for a trip or project |

## 🎨 Appearance

<p>
  <img src="https://img.shields.io/badge/Orange-F16E22?style=for-the-badge" alt="Orange">
  <img src="https://img.shields.io/badge/Green-44841A?style=for-the-badge" alt="Green">
  <img src="https://img.shields.io/badge/Raspberry-E70052?style=for-the-badge" alt="Raspberry">
  <img src="https://img.shields.io/badge/Blue-0B9CDA?style=for-the-badge" alt="Blue">
</p>

- Four main colours, each with a matching logo and icon.
- Light, dark or automatic theme (the one set in Windows).
- French, English, Spanish and Catalan.
- Side menu or tabs at the top.

## 🧰 Features

| Page | What it does |
|---|---|
| **Accounts** | Current accounts, savings, cards and PayPal, in the main currencies; transfers, linked cards (immediate or deferred debit, instalments), archiving |
| **Transactions** | Categories, search, editing, deletion with undo, expenses by category, transfers between accounts |
| **Import** | Bank statements without duplicates, with balance check and cancellation of an import |
| **Forecast** | Planned budget by category, for every month or a specific one, compared with the actual amounts |
| **Contracts and subscriptions** | Due dates, notice periods, detection of recurring debits |
| **Income** | Several salaries and other income, per person |
| **Trips, holidays and projects** | Planned and actual items, cost per day and per person, monthly savings needed |
| **Excel export** | Formatted workbook with formulas and native Excel charts |

- **Two-person budgeting** (off by default): shared expenses split between two people.
- **Backups**: before each import, every week and on demand, with a copy in a second folder (USB stick, NAS, OneDrive).
- **Scrolling ticker**: your prices, then news on cyberattacks on banks and insurers, and up to 5 RSS or Atom feeds of your choice.
- **Updates**: manual or automatic, file verified by its SHA-256 checksum.

### 🧩 Modules

Install only the ones you need from **Options › Modules**. Price modules keep one year of history, with charts and alerts.

| Module | Content | Data |
|---|---|---|
| **Currencies and rates** | Exchange rates, with a manual rate if needed | ECB, no key |
| **Cryptocurrencies** | Wallets, holdings and watchlist | CoinGecko, no key |
| **Gold and silver** | Bars and coins, value of the metal or market price | XAUS, no key |
| **Stock market** | Indices, stocks and portfolio | Twelve Data, Alpha Vantage or Finnhub, with your key |
| **Forex** | Currency pairs, live prices, candlesticks | ECB without a key; OANDA or Twelve Data live, with your key |
| **Loans and mortgages** | Fixed, variable or mixed rate, full schedule, early repayment, Euribor chart | ECB, no key |
| **Taxes** | Estimate of income tax on salaries and pensions in Spain and France, savings ideas, dates and official links | Rules included, updated separately |
| **Self-employment** | Invoices and expenses, modelos 303, 130, 115, 390, 180 and 347 in Spain, micro-entrepreneur in France | Your entries and statements |
| **Retirement and entitlements** | Retirement dates, estimated pensions, savings goal, 33 guides and reminders, in France and Spain | Guides included, updated separately |

The **Investments** page brings stocks, cryptocurrencies, gold and silver together: value, gain, dividends and share of each holding.

The Taxes, Self-employment and Retirement modules give estimates, not professional advice: check before filing or deciding.

### 🏦 Statements that can be imported

| Source | Format | Status |
|---|---|---|
| CaixaBank (Spain), account | .xls, .xlsx, .csv | Checked on a real .xls statement |
| CaixaBank, VISA card | Bank export | Checked on a real statement |
| Société Générale (France) | .xls | Checked on a real statement |
| PayPal | .csv | Checked on a real statement |
| Other banks | OFX, QIF, CSV, Excel or the template provided | OFX and QIF standard; columns to check for CSV and Excel |

CSV and Excel statements from other banks go through an import assistant. A bank can also be connected with your own Enable Banking key, read-only. Google Pay is not supported.

## 🔒 Security of your data

- The data file is encrypted with AES-256-GCM; the key is derived from your master password with scrypt.
- **The master password cannot be recovered.** If you lose it, the data and its backups can no longer be opened: keep it in a safe place.
- Your budget stays on your computer: no account to create. The tool goes online only for rates, prices, news and updates.
- Optional lock after a period of inactivity. API keys are stored encrypted with your data.

## 📦 Getting the tool

Stable versions are on the **[download page](https://github.com/Yeroushalaim/Budget-Tools-Releases/releases/latest)**:

- **`Budget.Tools_vX.Y.Z_Setup.exe`**: installs the tool in Program Files, with its shortcuts. Uninstall from Settings › Apps.
- **`Budget.Tools_vX.Y.Z.zip`**: portable version. Unzip, then run `Budget-Tools.exe`.

No .NET installation is needed. The program is not signed: on first launch, Windows may show "Windows protected your PC"; click "More info", then "Run anyway".

Data is in `%LOCALAPPDATA%\Budget Tools` (file `budget.btdb`, encrypted).

## 📌 Screenshots

All amounts, accounts and prices shown are fictitious.

**Transactions**

<img src="docs/images/en/operations.png" alt="Transactions">

**Forecast, light theme**

<img src="docs/images/en/plan.png" alt="Forecast, light theme">

**Contracts**

<img src="docs/images/en/contracts.png" alt="Contracts">

**Investments**

<img src="docs/images/en/portfolio.png" alt="Investments">

**Chart**

<img src="docs/images/en/chart.png" alt="Chart">

## 🛠 For developers

The source code is in a private repository; this section describes how it is organised.

| Folder | Content |
|---|---|
| `src/BudgetTools.Core` | Core without user interface: encryption, database, imports, contracts, income, currencies |
| `src/BudgetTools.Interface` | Shared user interface (WPF, Material Design), based on Network Tools |
| `src/BudgetTools.App` | WPF application and translations |
| `src/Modules` | Downloadable modules |
| `tests/BudgetTools.Tests` | Automated tests, with fictitious examples |
| `installeur` | Inno Setup script for the installer |
| `.github/workflows` | Automated build: translations, tests, vulnerable libraries, installer, publication |

Test and build on Windows, with the .NET 10 SDK:

```
dotnet test tests/BudgetTools.Tests -c Release
dotnet publish src/BudgetTools.App/BudgetTools.App.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o publie
```

## ⚖ Licence

Budget Tools is released under **License v2**: all rights reserved, free for any non-commercial use (individuals, associations, NGOs), downloads only from the official source (no redistribution), mandatory attribution ("Budget Tools — Yerou"), no modification or resale without written consent, and text and data mining and AI training are reserved. The tool is provided "as is", without warranty. See [LICENSE](LICENSE). Also in [Français](docs/LICENSE.fr.md) · [Español](docs/LICENSE.es.md) · [Català](docs/LICENSE.ca.md).

## 📚 Sources and licences

Budget Tools uses these external services and data, in line with their terms:

- **European Central Bank**: euro reference rates.
- **CoinGecko**: cryptocurrency prices (data provided by CoinGecko).
- **XAUS** (xaus.com): indicative gold and silver prices.
- **OANDA**, **Twelve Data**, **Alpha Vantage**, **Finnhub**: stock market and Forex, with your own key.
- **Security Magazine**, **The Hacker News**, **SecurityWeek**, **ZATAZ**: headlines of the news bar.
- Built in: **Material Design In XAML Toolkit**, **ClosedXML**, **ExcelDataReader**, **BouncyCastle**, **.NET** (MIT), **SQLite** (public domain).

Full list: [THIRD-PARTY-NOTICES.md](docs/THIRD-PARTY-NOTICES.md) (in French).

## ☕ Support

<a href="https://buymeacoffee.com/Yerou"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=1A1A1A&labelColor=FFDD00&color=FFDD00" alt="Buy me a coffee"></a>
