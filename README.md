# Pk Boundless Black 2 Randomizer

**v1.0.0** · **dezuvr** · **Windows** · **Pokémon Boundless Black 2 v1.0.6**

[Español](#español) · [English](#english)

## Español

Pk Boundless Black 2 Randomizer es una aplicación para Windows que genera una copia randomizada de Pokémon Boundless Black 2 v1.0.6 y conserva intacta la ROM original. dezuvr es el creador y desarrollador del randomizer.

> La publicación del código fuente completo está pendiente de autorización de FrostFalcon, creador del editor utilizado como base técnica.
>
> El ejecutable v1.0.0 es independiente del editor original y usa lectores NitroFS y NARC propios.

### Funcionalidades actuales

- **1.025 especies de las nueve generaciones.** Cada casilla de especie activada se sortea de forma independiente y con la misma probabilidad para cada especie elegible. Activa las opciones de legendarios y singulares para incluir las 1.025. El sorteo usa especies base y conserva las mecánicas de megaevolución.
- **Encuentros salvajes y claros ocultos.** Randomiza las casillas activas y conserva los niveles y las tasas de aparición.
- **Iniciales y entrenadores.** Cambia los tres iniciales entregados y los equipos de líderes, rivales, Alto Mando, campeones y Pokémon World Tournament (PWT). El selector de iniciales conserva los retratos y gritos originales.
- **Estáticos y regalos.** Randomiza cinco encuentros estáticos y cinco entregas cuyos scripts se han verificado.
- **Habilidades, movimientos y objetos.** Permite cambiar habilidades de especies y formas compatibles, movimientos aprendidos por nivel y de entrenadores, y objetos equipados y de claros ocultos. Conserva los objetos clave, las megapiedras y los movimientos identificados como necesarios para el progreso o la evolución.
- **Preferencia STAB configurable.** La opción **Favorecer movimientos STAB** aumenta el peso de los movimientos que coinciden con cualquiera de los tipos del Pokémon. Se ajusta del 0 % al 100 % en pasos de 5 % y empieza en 30 %. Con ese valor, un movimiento STAB tiene peso 1,3 y cualquier otro movimiento elegible tiene peso 1. Se aplica a los movimientos por nivel y a los de entrenadores, incluido el PWT.
- **Semillas reproducibles.** La misma ROM original, semilla y configuración generan la misma ROM de salida. El programa puede generar una semilla nueva y guarda la utilizada junto con los cambios en un registro `.randomizer.txt`.

### Compatibilidad y desarrollo

La versión compatible es **Pokémon Boundless Black 2 v1.0.6**. El randomizer procesa los datos de encuentros de **Teselia y Johto**. La integridad de la ROM se ha comprobado a nivel de datos. Sigue pendiente verificar los encuentros en juego en ambas regiones y cómo DexNav refleja los cambios.

La **randomización progresiva** y la **compatibilidad con futuras versiones** de Boundless Black 2 están en desarrollo. [Notas técnicas y límites de cobertura](Docs/BoundlessBlack2Randomizer.md).

### Instalación

Necesitas Windows y .NET Framework 4.8 o una versión compatible posterior. Descarga el ZIP de la versión v1.0.0, extráelo en una carpeta donde puedas guardar archivos y abre `PkBoundlessBlack2Randomizer.exe`. [GitHub Releases](https://github.com/dezuvr/Pk-Boundless-Black-2-Randomizer/releases) · [Descarga de .NET Framework 4.8](https://dotnet.microsoft.com/es-es/download/dotnet-framework/net48).

Si ya tienes acceso al código fuente completo, instala Visual Studio con la carga de trabajo **Desarrollo de escritorio de .NET** y el **Developer Pack de .NET Framework 4.8**. Desde la raíz del proyecto, ejecuta este comando en la PowerShell para desarrolladores de Visual Studio. El proyecto del randomizer se compila por separado y no requiere paquetes NuGet.

```powershell
msbuild .\Randomizer\PkBoundlessBlack2Randomizer.csproj /p:Configuration=Release
```

El ejecutable se genera en `bin/Randomizer/Release/PkBoundlessBlack2Randomizer.exe`.

La primera vez que seleccionas la ROM original, el programa descarga dos fuentes públicas de GitHub, comprueba sus huellas y genera el catálogo de especies junto al ejecutable. La primera preparación requiere conexión a Internet. Con el catálogo guardado, puedes usar el programa sin conexión. [Preparación local y procedencia de los componentes](Docs/ProcedenciaYLicencias.md).

### Uso

1. Abre el ejecutable y selecciona tu ROM original de **Pokémon Boundless Black 2 v1.0.6** en **ROM original**.
2. Marca las opciones de randomización y decide si quieres incluir Pokémon legendarios y singulares. Si activas la randomización de movimientos, puedes ajustar la preferencia STAB.
3. Introduce una semilla para repetir una partida, pulsa **Nueva semilla** o deja el campo vacío para generar una automáticamente.
4. Elige un nombre y una ubicación nuevos para el archivo `.nds` en **Nueva ROM** y pulsa **Generar ROM**.
5. Usa la copia generada para jugar. Consulta la semilla y los cambios en el registro `.randomizer.txt` que se guarda junto a la copia.

### Créditos y derechos

- **dezuvr** · Creador y desarrollador de Pk Boundless Black 2 Randomizer.
- **FrostFalcon** · Creador de Frost's Ultimate Gen 5 Editor, utilizado como base técnica. [Repositorio original](https://github.com/FrostFalcon/FrostsGen5Editor).
- **magickappy** · Creador de Pokémon Boundless Black 2. [Sitio del proyecto](https://magickappy.github.io/boundless-black-2/) · [Repositorio original](https://github.com/magickappy/boundless-black-2).

Este es un proyecto independiente, no oficial y sin ánimo de lucro. Los derechos originales pertenecen a sus respectivos propietarios. La distribución excluye las ROM y las partidas guardadas.

---

## English

Pk Boundless Black 2 Randomizer is a Windows application that creates a randomized copy of Pokémon Boundless Black 2 v1.0.6 and keeps the original ROM intact. dezuvr created and develops the randomizer.

> The release of the complete source code is pending permission from FrostFalcon, creator of the editor used as the technical foundation.
>
> The v1.0.0 executable runs independently of the original editor and uses its own NitroFS and NARC readers.

### Current features

- **1,025 species across all nine generations.** Each enabled species slot is sampled independently, with equal odds for every eligible species. Enable both the Legendary and Mythical Pokémon options to include all 1,025. The randomizer selects base species and preserves Mega Evolution mechanics.
- **Wild encounters and Hidden Grottos.** Randomizes active slots while preserving levels and encounter rates.
- **Starters and Trainers.** Changes all three starter Pokémon and teams for Gym Leaders, rivals, the Elite Four, Champions, and the Pokémon World Tournament (PWT). The starter selection screen retains its original portraits and cries.
- **Static and gift Pokémon.** Randomizes five static encounters and five gifts with verified scripts.
- **Abilities, moves, and items.** Randomizes abilities for supported species and forms, level-up and Trainer moves, and held and Hidden Grotto items. Preserves key items, Mega Stones, and moves identified as required for progression or evolution.
- **Configurable STAB preference.** The **Favorecer movimientos STAB** option gives extra weight to moves that match either of a Pokémon's types. The bonus ranges from 0% to 100% in 5% increments and defaults to 30%. At 30%, a STAB move has a weight of 1.3 and any other eligible move has a weight of 1. This applies to level-up and Trainer moves, including the PWT.
- **Reproducible seeds.** The same original ROM, seed, and settings produce the same output ROM. The app can generate a seed and records it alongside the changes in a `.randomizer.txt` log.

### Compatibility and development

The supported version is **Pokémon Boundless Black 2 v1.0.6**. The randomizer processes encounter data for **Unova and Johto**. ROM integrity has been checked at the data level. In-game verification of encounters in both regions and how DexNav reflects the changes is still pending.

**Progressive randomization** and **support for future versions** of Boundless Black 2 are in development. [Technical notes and coverage limits in Spanish](Docs/BoundlessBlack2Randomizer.md).

### Installation

The app runs on Windows with .NET Framework 4.8 or a later compatible version. Download the v1.0.0 ZIP, extract it to a writable folder, and open `PkBoundlessBlack2Randomizer.exe`. [GitHub Releases](https://github.com/dezuvr/Pk-Boundless-Black-2-Randomizer/releases) · [Download .NET Framework 4.8](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48).

If you already have access to the complete source code, install Visual Studio with the **.NET desktop development** workload and the **.NET Framework 4.8 Developer Pack**. Run the following command from the project root in Visual Studio's Developer PowerShell. The randomizer project builds separately and needs no NuGet packages.

```powershell
msbuild .\Randomizer\PkBoundlessBlack2Randomizer.csproj /p:Configuration=Release
```

The executable is built at `bin/Randomizer/Release/PkBoundlessBlack2Randomizer.exe`.

When you first select the original ROM, the app downloads two public sources from GitHub, verifies their hashes, and creates the species catalog alongside the executable. Initial setup requires an internet connection. Once the catalog is saved, the app can run offline. [Local setup and component provenance in Spanish](Docs/ProcedenciaYLicencias.md).

### Usage

1. Open the executable and select your original **Pokémon Boundless Black 2 v1.0.6** ROM under **ROM original**.
2. Choose your randomization options and whether to include Legendary and Mythical Pokémon. If move randomization is enabled, you can adjust the STAB preference.
3. Enter a seed to reproduce a run, click **Nueva semilla** for a fresh seed, or leave the field blank to generate one automatically.
4. Choose a new name and location for the `.nds` file under **Nueva ROM** and click **Generar ROM**.
5. Play the generated copy. The `.randomizer.txt` log saved alongside it contains the seed and a record of the changes.

### Credits and rights

- **dezuvr** · Creator and developer of Pk Boundless Black 2 Randomizer.
- **FrostFalcon** · Creator of Frost's Ultimate Gen 5 Editor, used as the technical foundation. [Original repository](https://github.com/FrostFalcon/FrostsGen5Editor).
- **magickappy** · Creator of Pokémon Boundless Black 2. [Project website](https://magickappy.github.io/boundless-black-2/) · [Original repository](https://github.com/magickappy/boundless-black-2).

This is an independent, unofficial, nonprofit project. The original rights belong to their respective owners. ROMs and save files are excluded from distribution.
