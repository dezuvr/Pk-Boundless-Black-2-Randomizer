# Pk Boundless Black 2 Randomizer

**v1.0.0** · **dezuvr** · **Windows** · **Pokémon Boundless Black 2 v1.0.6**

[Español](#español) · [English](#english)

## Español

Pk Boundless Black 2 Randomizer es una aplicación para Windows que genera una copia randomizada de Pokémon Boundless Black 2 v1.0.6 y conserva intacta la ROM original. dezuvr es el creador y desarrollador del randomizer.

> Pk Boundless Black 2 Randomizer es un proyecto independiente y no está respaldado por FrostFalcon. El ejecutable independiente usa lectores NitroFS y NARC propios.
>
> FrostFalcon rechazó la autorización para distribuir el código de su editor y el ejecutable basado en él. La compilación independiente usa código propio y genera el catálogo a partir de la ROM del usuario y datos de PokéAPI. [Procedencia y licencias](Docs/ProcedenciaYLicencias.md).

### Funcionalidades actuales

- **1.025 especies de las nueve generaciones.** En el modo estándar, cada casilla se sortea de forma independiente y con la misma probabilidad para cada especie elegible. Activa las opciones de legendarios y singulares para incluir las 1.025. El sorteo usa especies base y conserva las mecánicas de megaevolución.
- **Encuentros salvajes y claros ocultos.** Randomiza las casillas activas y conserva los niveles y las tasas de aparición.
- **Iniciales y entrenadores.** Cambia los tres iniciales entregados y los equipos de líderes, rivales, Alto Mando, campeones y Pokémon World Tournament (PWT). El selector de iniciales conserva los retratos y gritos originales.
- **Estáticos y regalos.** Randomiza cinco encuentros estáticos y cinco entregas cuyos scripts se han verificado.
- **Habilidades, movimientos y objetos.** Permite cambiar habilidades de especies y formas compatibles, movimientos aprendidos por nivel y de entrenadores, y objetos equipados y de claros ocultos. Conserva los objetos clave, las megapiedras y los movimientos identificados como necesarios para el progreso o la evolución.
- **Preferencia STAB configurable.** La opción **Favorecer movimientos STAB** aumenta el peso de los movimientos que coinciden con cualquiera de los tipos del Pokémon. Se ajusta del 0 % al 100 % en pasos de 5 % y empieza en 30 %. Con ese valor, un movimiento STAB tiene peso 1,3 y cualquier otro movimiento elegible tiene peso 1. Se aplica a los movimientos por nivel y a los de entrenadores, incluido el PWT.
- **Semillas reproducibles.** La misma ROM original, semilla y configuración generan la misma ROM de salida. El programa puede generar una semilla nueva y guarda la utilizada junto con los cambios en un registro `.randomizer.txt`.

### Compatibilidad y desarrollo

La versión compatible es **Pokémon Boundless Black 2 v1.0.6**. El randomizer procesa los datos de encuentros de **Teselia y Johto**. La integridad de la ROM se ha comprobado a nivel de datos. Sigue pendiente verificar los encuentros en juego en ambas regiones y cómo DexNav refleja los cambios.

La **randomización progresiva por nivel ya está implementada**. Favorece especies con estadísticas base más altas a medida que sube el nivel original de la casilla y todas las especies elegibles conservan una probabilidad positiva. La opción viene desactivada. Su validación en juego y la **compatibilidad con futuras versiones** de Boundless Black 2 siguen pendientes. [Notas técnicas y límites de cobertura](Docs/BoundlessBlack2Randomizer.md).

### Instalación

Para probar la compilación local v1.0.0 necesitas Windows y .NET Framework 4.8 o una versión compatible posterior. Extrae el ZIP local en una carpeta con permisos de escritura y abre `PkBoundlessBlack2Randomizer.exe`. [Descarga de .NET Framework 4.8](https://dotnet.microsoft.com/es-es/download/dotnet-framework/net48).

Si tienes acceso al código fuente del randomizer independiente, instala Visual Studio con la carga de trabajo **Desarrollo de escritorio de .NET** y el **Developer Pack de .NET Framework 4.8**. Desde la raíz del proyecto, ejecuta este comando en la PowerShell para desarrolladores de Visual Studio. El proyecto del randomizer se compila por separado y no requiere paquetes NuGet.

```powershell
msbuild .\Randomizer\PkBoundlessBlack2Randomizer.csproj /p:Configuration=Release
```

El ejecutable se genera en `bin/Randomizer/Release/PkBoundlessBlack2Randomizer.exe`.

La primera vez que seleccionas la ROM original, el programa lee los nombres y los registros de especies y formas de la ROM. Descarga y verifica un CSV de PokéAPI para cotejar la Pokédex Nacional, la generación y los filtros de legendarios y singulares. Guarda el catálogo de **1.025 especies y 389 formas** junto al ejecutable. Una vez generado, puedes usar el programa sin conexión. [Preparación local y procedencia de los componentes](Docs/ProcedenciaYLicencias.md).

### Uso

1. Abre el ejecutable y selecciona tu ROM original de **Pokémon Boundless Black 2 v1.0.6** en **ROM original**.
2. Marca las opciones de randomización y decide si quieres incluir Pokémon legendarios y singulares. Si activas la randomización de movimientos, puedes ajustar la preferencia STAB.
3. Introduce una semilla para repetir una partida, pulsa **Nueva semilla** o deja el campo vacío para generar una automáticamente.
4. Elige un nombre y una ubicación nuevos para el archivo `.nds` en **Nueva ROM** y pulsa **Generar ROM**.
5. Usa la copia generada para jugar. Consulta la semilla y los cambios en el registro `.randomizer.txt` que se guarda junto a la copia.

### Créditos y derechos

- **dezuvr** · Creador y desarrollador de Pk Boundless Black 2 Randomizer.
- **FrostFalcon** · Creador de Frost's Ultimate Gen 5 Editor, base técnica de las primeras pruebas. [Repositorio original](https://github.com/FrostFalcon/FrostsGen5Editor).
- **magickappy** · Creador de Pokémon Boundless Black 2. [Sitio del proyecto](https://magickappy.github.io/boundless-black-2/) · [Repositorio original](https://github.com/magickappy/boundless-black-2).

Este es un proyecto independiente, no oficial y sin ánimo de lucro. Los derechos originales pertenecen a sus respectivos propietarios. La distribución excluye las ROM y las partidas guardadas.

---

## English

Pk Boundless Black 2 Randomizer is a Windows application that creates a randomized copy of Pokémon Boundless Black 2 v1.0.6 and keeps the original ROM intact. dezuvr created and develops the randomizer.

> Pk Boundless Black 2 Randomizer is an independent project and is not endorsed by FrostFalcon. The standalone executable uses its own NitroFS and NARC readers.
>
> FrostFalcon declined permission to distribute the editor's code and the executable based on it. The standalone build uses its own code and generates the catalog from the user's ROM and PokéAPI data. [Component provenance and licensing in Spanish](Docs/ProcedenciaYLicencias.md).

### Current features

- **1,025 species across all nine generations.** In standard mode, each slot is sampled independently, with equal odds for every eligible species. Enable both the Legendary and Mythical Pokémon options to include all 1,025. The randomizer selects base species and preserves Mega Evolution mechanics.
- **Wild encounters and Hidden Grottos.** Randomizes active slots while preserving levels and encounter rates.
- **Starters and Trainers.** Changes all three starter Pokémon and teams for Gym Leaders, rivals, the Elite Four, Champions, and the Pokémon World Tournament (PWT). The starter selection screen retains its original portraits and cries.
- **Static and gift Pokémon.** Randomizes five static encounters and five gifts with verified scripts.
- **Abilities, moves, and items.** Randomizes abilities for supported species and forms, level-up and Trainer moves, and held and Hidden Grotto items. Preserves key items, Mega Stones, and moves identified as required for progression or evolution.
- **Configurable STAB preference.** The **Favorecer movimientos STAB** option gives extra weight to moves that match either of a Pokémon's types. The bonus ranges from 0% to 100% in 5% increments and defaults to 30%. At 30%, a STAB move has a weight of 1.3 and any other eligible move has a weight of 1. This applies to level-up and Trainer moves, including the PWT.
- **Reproducible seeds.** The same original ROM, seed, and settings produce the same output ROM. The app can generate a seed and records it alongside the changes in a `.randomizer.txt` log.

### Compatibility and development

The supported version is **Pokémon Boundless Black 2 v1.0.6**. The randomizer processes encounter data for **Unova and Johto**. ROM integrity has been checked at the data level. In-game verification of encounters in both regions and how DexNav reflects the changes is still pending.

**Level-based progressive randomization is implemented** as an optional setting. It increasingly favors species with higher base stat totals as the original slot level rises, while every eligible species retains a chance of selection. The option is off by default. In-game verification and **support for future versions** of Boundless Black 2 are still pending. [Technical notes and coverage limits in Spanish](Docs/BoundlessBlack2Randomizer.md).

### Installation

To test the local v1.0.0 build, use Windows with .NET Framework 4.8 or a later compatible version. Extract the local ZIP to a writable folder and open `PkBoundlessBlack2Randomizer.exe`. [Download .NET Framework 4.8](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48).

If you have access to the standalone randomizer's source code, install Visual Studio with the **.NET desktop development** workload and the **.NET Framework 4.8 Developer Pack**. Run the following command from the project root in Visual Studio's Developer PowerShell. The randomizer project builds separately and needs no NuGet packages.

```powershell
msbuild .\Randomizer\PkBoundlessBlack2Randomizer.csproj /p:Configuration=Release
```

The executable is built at `bin/Randomizer/Release/PkBoundlessBlack2Randomizer.exe`.

When you first select the original ROM, the app reads species names and records from the ROM. It downloads and verifies a PokéAPI CSV for National Pokédex IDs, generations, and the Legendary and Mythical filters. It saves a catalog of **1,025 species and 389 forms** alongside the executable. Once the catalog is ready, the app can run offline. [Local setup and component provenance in Spanish](Docs/ProcedenciaYLicencias.md).

### Usage

1. Open the executable and select your original **Pokémon Boundless Black 2 v1.0.6** ROM under **ROM original**.
2. Choose your randomization options and whether to include Legendary and Mythical Pokémon. If move randomization is enabled, you can adjust the STAB preference.
3. Enter a seed to reproduce a run, click **Nueva semilla** for a fresh seed, or leave the field blank to generate one automatically.
4. Choose a new name and location for the `.nds` file under **Nueva ROM** and click **Generar ROM**.
5. Play the generated copy. The `.randomizer.txt` log saved alongside it contains the seed and a record of the changes.

### Credits and rights

- **dezuvr** · Creator and developer of Pk Boundless Black 2 Randomizer.
- **FrostFalcon** · Creator of Frost's Ultimate Gen 5 Editor, the technical basis of the initial experiments. [Original repository](https://github.com/FrostFalcon/FrostsGen5Editor).
- **magickappy** · Creator of Pokémon Boundless Black 2. [Project website](https://magickappy.github.io/boundless-black-2/) · [Original repository](https://github.com/magickappy/boundless-black-2).

This is an independent, unofficial, nonprofit project. The original rights belong to their respective owners. ROMs and save files are excluded from distribution.
