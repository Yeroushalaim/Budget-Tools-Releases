<p align="center"><a href="../README.md">English</a> · <a href="README.fr.md">Français</a> · <b>Español</b> · <a href="README.ca.md">Català</a></p>

<p align="center">
  <img src="images/logo.png" width="96" alt="Budget Tools">
</p>

<h1 align="center">Budget Tools</h1>

<p align="center"><b>Presupuesto personal para Windows, con estilo Material Design</b><br>
<!-- version -->Versión 1.5.0 «Fugger» estable<!-- /version --></p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-E70052?style=flat-square" alt="Windows 10 | 11">
  <img src="https://img.shields.io/badge/.NET-10-E70052?style=flat-square" alt=".NET 10">
  <img src="https://img.shields.io/badge/WPF-Material%20Design-E70052?style=flat-square" alt="WPF Material Design">
  <img src="https://img.shields.io/badge/idiomas-FR%20%7C%20EN%20%7C%20ES%20%7C%20CA-E70052?style=flat-square" alt="FR | EN | ES | CA">
  <img src="https://img.shields.io/badge/permisos-sin%20administrador-5A4C42?style=flat-square" alt="Sin permisos de administrador">
</p>

---

## 💶 De un vistazo

Budget Tools reúne sus cuentas bancarias, facturas, suscripciones, ingresos, viajes e inversiones en su ordenador con Windows. Todo está en un único archivo cifrado, que se abre con una contraseña maestra. El **Panel** resume el mes en ocho recuadros.

<img src="images/es/dashboard.png" alt="Panel">

| Recuadro | Qué muestra |
|---|---|
| Ingresos mensuales · Gastos mensuales · Disponible al mes | Ingresos regulares, contratos y ahorro, llevados a un mes |
| Patrimonio total | Cuentas, más criptomonedas, metales preciosos y bolsa si utiliza estos módulos |
| Gastos · Tasa de ahorro | Gastos del mes en curso comparados con lo previsto, y parte ahorrada |
| Próximo vencimiento · Proyecto en curso | Próximo pago, y avance del ahorro para un viaje o proyecto |

## 🎨 Apariencia

<p>
  <img src="https://img.shields.io/badge/Naranja-F16E22?style=for-the-badge" alt="Naranja">
  <img src="https://img.shields.io/badge/Verde-44841A?style=for-the-badge" alt="Verde">
  <img src="https://img.shields.io/badge/Frambuesa-E70052?style=for-the-badge" alt="Frambuesa">
  <img src="https://img.shields.io/badge/Azul-0B9CDA?style=for-the-badge" alt="Azul">
</p>

- Cuatro colores principales, cada uno con su logotipo e icono.
- Tema claro, oscuro o automático (el de Windows).
- Francés, inglés, español y catalán.
- Menú lateral o pestañas en la parte superior.

## 🧰 Funciones

| Página | Qué hace |
|---|---|
| **Cuentas** | Cuentas corrientes, ahorro, tarjetas y PayPal, en las principales divisas; transferencias, tarjetas vinculadas (cargo inmediato o diferido, compras aplazadas), archivado |
| **Movimientos** | Categorías, búsqueda, modificación, eliminación con deshacer, gastos por categoría, transferencias entre cuentas |
| **Importación** | Extractos bancarios sin duplicados, con control del saldo y anulación de una importación |
| **Previsión** | Presupuesto previsto por categoría, para todos los meses o uno concreto, comparado con lo real |
| **Contratos y suscripciones** | Vencimientos, plazos de preaviso, detección de cargos periódicos |
| **Ingresos** | Varios salarios y otros ingresos, por persona |
| **Viajes, vacaciones y proyectos** | Partidas previstas y reales, coste por día y por persona, ahorro mensual necesario |
| **Exportación a Excel** | Libro con formato, fórmulas y gráficos nativos de Excel |

- **Gestión en pareja** (desactivada por defecto): gastos compartidos repartidos entre dos personas.
- **Copias de seguridad**: antes de cada importación, cada semana y cuando quiera, con copia en una segunda carpeta (memoria USB, NAS, OneDrive).
- **Barra desplazable**: sus cotizaciones y luego los ciberataques contra bancos y aseguradoras, y hasta 5 canales RSS o Atom a su elección.
- **Actualizaciones**: manuales o automáticas; el archivo se comprueba con su huella SHA-256.

### 🧩 Módulos

Instale solo los que necesite, desde **Opciones › Módulos**. Los módulos de cotizaciones conservan un año de historial, con gráficos y alertas.

| Módulo | Contenido | Datos |
|---|---|---|
| **Divisas y tipos** | Tipos de cambio, con entrada manual si hace falta | BCE, sin clave |
| **Criptomonedas** | Monederos, activos y lista de seguimiento | CoinGecko, sin clave |
| **Oro y plata** | Lingotes y monedas, valor del metal o precio de mercado | XAUS, sin clave |
| **Bolsa** | Índices, acciones y cartera | Twelve Data, Alpha Vantage o Finnhub, con su clave |
| **Forex** | Pares de divisas, cotizaciones en directo, velas | BCE sin clave; OANDA o Twelve Data en directo, con su clave |
| **Préstamos e hipotecas** | Tipo fijo, variable o mixto, cuadro completo, amortización anticipada, gráfico del euríbor | BCE, sin clave |
| **Impuestos** | Estimación del impuesto sobre salarios y pensiones en España y Francia, ideas para pagar menos, fechas y enlaces oficiales | Reglas incluidas, actualizadas aparte |
| **Actividad por cuenta propia** | Facturas y gastos, modelos 303, 130, 115, 390, 180 y 347 en España, micro-entrepreneur en Francia | Sus datos y extractos |
| **Jubilación y derechos** | Fechas de jubilación, pensiones estimadas, objetivo de ahorro, 33 fichas y avisos, en Francia y España | Fichas incluidas, actualizadas aparte |

La página **Inversiones** reúne acciones, criptomonedas, oro y plata: valor, ganancia, dividendos y peso de cada posición.

Los módulos Impuestos, Actividad por cuenta propia y Jubilación dan estimaciones, no asesoramiento profesional: compruebe antes de declarar o decidir.

### 🏦 Extractos compatibles

| Origen | Formato | Estado |
|---|---|---|
| CaixaBank (España), cuenta | .xls, .xlsx, .csv | Comprobado con un extracto real .xls |
| CaixaBank, tarjeta VISA | Exportación del banco | Comprobado con un extracto real |
| Société Générale (Francia) | .xls | Comprobado con un extracto real |
| PayPal | .csv | Comprobado con un extracto real |
| Otros bancos | OFX, QIF, CSV, Excel o la plantilla incluida | OFX y QIF estándar; columnas por comprobar en CSV y Excel |

Los extractos CSV y Excel de otros bancos pasan por un asistente de importación. También se puede conectar un banco con su propia clave de Enable Banking, solo de lectura. Google Pay no es compatible.

## 🔒 Seguridad de sus datos

- El archivo de datos está cifrado con AES-256-GCM; la clave se obtiene de su contraseña maestra con scrypt.
- **La contraseña maestra no se puede recuperar.** Si la pierde, los datos y sus copias de seguridad ya no se podrán abrir: guárdela en un lugar seguro.
- Su presupuesto se queda en su ordenador: no hay que crear ninguna cuenta. La herramienta solo se conecta a Internet para los tipos, las cotizaciones, las noticias y las actualizaciones.
- Bloqueo opcional tras un periodo de inactividad. Las claves de API se guardan cifradas con sus datos.

## 📦 Obtener la herramienta

Las versiones estables están en la **[página de descargas](https://github.com/Yeroushalaim/Budget-Tools-Releases/releases/latest)**:

- **`Budget.Tools_vX.Y.Z_Setup.exe`**: instala la herramienta en Program Files, con sus accesos directos. Se desinstala desde Configuración › Aplicaciones.
- **`Budget.Tools_vX.Y.Z.zip`**: versión portátil. Descomprima y ejecute `Budget-Tools.exe`.

No hace falta instalar .NET. El programa no está firmado: la primera vez, Windows puede mostrar «Windows protegió su PC»; haga clic en «Más información» y después en «Ejecutar de todas formas».

Los datos están en `%LOCALAPPDATA%\Budget Tools` (archivo `budget.btdb`, cifrado).

## 📌 Capturas

Todos los importes, cuentas y cotizaciones que se muestran son ficticios.

**Movimientos**

<img src="images/es/operations.png" alt="Movimientos">

**Previsión, tema claro**

<img src="images/es/plan.png" alt="Previsión, tema claro">

**Contratos**

<img src="images/es/contracts.png" alt="Contratos">

**Inversiones**

<img src="images/es/portfolio.png" alt="Inversiones">

**Gráfico**

<img src="images/es/chart.png" alt="Gráfico">

## 🛠 Para desarrolladores

El código fuente está en un repositorio privado; esta parte describe su organización.

| Carpeta | Contenido |
|---|---|
| `src/BudgetTools.Core` | Núcleo sin interfaz: cifrado, base de datos, importaciones, contratos, ingresos, divisas |
| `src/BudgetTools.Interface` | Interfaz común (WPF, Material Design), basada en Network Tools |
| `src/BudgetTools.App` | Aplicación WPF y traducciones |
| `src/Modules` | Módulos descargables |
| `tests/BudgetTools.Tests` | Pruebas automáticas, con ejemplos ficticios |
| `installeur` | Script Inno Setup del instalador |
| `.github/workflows` | Compilación automática: traducciones, pruebas, bibliotecas vulnerables, instalador, publicación |

Probar y compilar en Windows, con el SDK de .NET 10:

```
dotnet test tests/BudgetTools.Tests -c Release
dotnet publish src/BudgetTools.App/BudgetTools.App.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o publie
```

## ⚖ Licencia

Budget Tools se publica con la **Licencia v2**: todos los derechos reservados, gratuito para cualquier uso no comercial (particulares, asociaciones, ONG), descarga solo desde la fuente oficial (sin redistribución), atribución obligatoria («Budget Tools — Yerou»), sin modificación ni reventa sin acuerdo por escrito, y reserva frente a la minería de datos y el entrenamiento de IA. La herramienta se ofrece «tal cual», sin garantía. Ver [LICENSE.es.md](LICENSE.es.md). También en [English](../LICENSE) · [Français](LICENSE.fr.md) · [Català](LICENSE.ca.md).

## 📚 Fuentes y licencias

Budget Tools utiliza estos servicios y datos externos, respetando sus condiciones:

- **Banco Central Europeo**: tipos de referencia del euro.
- **CoinGecko**: cotizaciones de criptomonedas (datos proporcionados por CoinGecko).
- **XAUS** (xaus.com): cotizaciones indicativas del oro y la plata.
- **OANDA**, **Twelve Data**, **Alpha Vantage**, **Finnhub**: bolsa y Forex, con su propia clave.
- **Security Magazine**, **The Hacker News**, **SecurityWeek**, **ZATAZ**: titulares de la barra de noticias.
- Integrados: **Material Design In XAML Toolkit**, **ClosedXML**, **ExcelDataReader**, **BouncyCastle**, **.NET** (MIT), **SQLite** (dominio público).

Lista completa: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) (en francés).

## ☕ Apoyar

<a href="https://buymeacoffee.com/Yerou"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=1A1A1A&labelColor=FFDD00&color=FFDD00" alt="Buy me a coffee"></a>
