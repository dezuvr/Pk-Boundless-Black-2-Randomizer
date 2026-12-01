# Procedencia, licencias y preparación local

**Pk Boundless Black 2 Randomizer v1.0.0** · desarrollador **dezuvr** · **Pokémon Boundless Black 2 v1.0.6**

## Componentes

| Componente | Procedencia y condiciones |
|---|---|
| Randomizer, interfaz, semilla, STAB, validación y herramientas propias | Código desarrollado para el proyecto de dezuvr. No se asigna una licencia nueva en esta revisión. |
| `NitroFileIndex.cs` | Lector FNT propio implementado a partir de la descripción pública de GBATEK. Resuelve cada ruta recorriendo sus componentes en la FNT, comprueba los límites de las entradas y valida el parentesco de los directorios recorridos. No incorpora código de la referencia. [GBATEK, NitroROM y NitroARC](https://mgba-emu.github.io/gbatek/#ds-cartridge-nitrorom-and-nitroarc-file-systems). |
| `NitroRom.cs` | Acceso a los intervalos FAT y a los miembros NARC desarrollado para el randomizer. La comparación con los lectores de FrostFalcon no identificó código reutilizado en este archivo. Usa el nuevo lector FNT y conserva las comprobaciones y la escritura de longitud constante. |
| Frost's Ultimate Gen 5 Editor v6.0.0 | **FrostFalcon** creó el editor utilizado en las primeras pruebas. Según la comunicación recibida por dezuvr, rechazó la autorización para redistribuir su código y el ejecutable basado en él. El randomizer es independiente y carece de respaldo de FrostFalcon. El editor que permanece en la carpeta de trabajo, sus derivados, recursos y binarios quedan fuera de cualquier publicación. [Proyecto original](https://github.com/FrostFalcon/FrostsGen5Editor) · [Versión 6.0.0](https://github.com/FrostFalcon/FrostsGen5Editor/releases/tag/6.0.0). |
| .NET Framework 4.8 y Windows Forms | Bibliotecas de Microsoft instaladas en Windows, incluido `System.Net.Http` para descargar las fuentes del catálogo. El ZIP no empaqueta DLL del runtime. El proyecto no requiere paquetes NuGet. [Runtime oficial y Developer Pack](https://dotnet.microsoft.com/es-es/download/dotnet-framework/net48). |
| ROM de Boundless Black 2 | **magickappy** creó el hack. La ROM del usuario aporta los nombres internos, los registros personales y los punteros a formas alternativas. El randomizer lee estos datos en el equipo del usuario. La guía queda fuera de la generación y del paquete. [Proyecto de magickappy](https://github.com/magickappy/boundless-black-2). |
| Formato de mensajes de DS | `RomSpeciesNames.cs` implementa un lector propio de la estructura de mensajes de quinta generación mediante sus campos y la rotación de claves. [Referencia técnica de PPRE](https://github.com/skeetcha/PPRE-1/blob/master/gentxt.py#L69-L111). |
| `pokemon_species.csv` | PokéAPI aporta el número Nacional, los identificadores, la generación y la clasificación de legendarios y singulares. El ejecutable descarga la revisión fijada para uso local. PokéAPI publica su trabajo bajo BSD-3-Clause, que exige conservar sus avisos y condiciones si se redistribuye material cubierto por esa licencia. Los nombres de Pokémon siguen sujetos a los derechos de sus titulares. [Licencia de PokéAPI](https://github.com/PokeAPI/pokeapi/blob/de6760be38b60a3024f1d9054330ff265f0dc619/LICENSE.md). |

El ZIP v1.0.0 contiene únicamente el ejecutable independiente. La ROM, el HTML, el CSV, el catálogo generado y las partidas guardadas quedan fuera de la distribución. La revisión de redistribución se aplica al contenido del ZIP. El proyecto es independiente, no oficial y sin ánimo de lucro, y los derechos originales pertenecen a sus respectivos propietarios.

## Auditoría de código fuente

El proyecto independiente compila los siguientes 14 archivos de `Randomizer/`.

| Función | Archivos |
|---|---|
| Inicio, interfaz y metadatos de versión | `Program.cs`, `RandomizerForm.cs`, `AssemblyInfo.cs` |
| Lectura y escritura de NitroFS, FAT y NARC | `NitroFileIndex.cs`, `NitroRom.cs`, `RomPatch.cs` |
| Randomización, semilla y ponderación progresiva | `RomRandomizer.cs`, `BattleTables.cs`, `ScriptedPokemon.cs`, `SeedRandom.cs`, `SpeciesPicker.cs` |
| Catálogo y lectura de sus fuentes | `SpeciesCatalog.cs`, `SpeciesCatalogSources.cs`, `RomSpeciesNames.cs` |

Se compararon estos archivos, mediante el analizador C# de Roslyn, con los 128 archivos C# de Frost's Ultimate Gen 5 Editor v6.0.0. Se verificaron 127 copias locales contra sus huellas Git en el árbol oficial. Para el archivo restante, `FileNameTable.cs`, se consultó su revisión original porque la copia local había sido modificada. La búsqueda de secuencias idénticas de 28 elementos léxicos encontró seis ventanas solapadas, todas en las directivas estándar `using System…`. La revisión de la implementación comprobó que la resolución FNT por componentes y las operaciones FAT y NARC se realizan en los lectores propios. La coincidencia literal ayuda a detectar reutilización y no reconstruye el historial de autoría. [Árbol oficial de FrostFalcon v6.0.0](https://github.com/FrostFalcon/FrostsGen5Editor/tree/572e4c2e242d18e6a2a3a9d166b143143d66c3f8).

Los símbolos de Debug y Release contienen los nombres de las fuentes del proyecto independiente. Sus binarios carecen de `FileNameTable` y de recursos administrados incrustados. Sus siete referencias de ensamblado pertenecen a .NET Framework. Para compilar o preparar una distribución se usa únicamente `Randomizer/PkBoundlessBlack2Randomizer.csproj`. La solución y la sonda de Ruta 19 que usan el editor histórico quedan fuera de esta compilación y de cualquier distribución.

## Preparación automática del catálogo

Extrae el ZIP en una carpeta con permisos de escritura. Abre el ejecutable y selecciona tu ROM original de Boundless Black 2 **v1.0.6**. El programa comprueba su SHA-256 y la abre en modo de solo lectura. Si falta un catálogo válido, descarga la revisión fijada de PokéAPI y comprueba su SHA-256. El proceso no envía la ROM ni la configuración de randomización. [CSV de PokéAPI](https://raw.githubusercontent.com/PokeAPI/pokeapi/de6760be38b60a3024f1d9054330ff265f0dc619/data/v2/csv/pokemon_species.csv).

La aplicación guarda `BoundlessBlack2Species.json` junto al ejecutable cuando los datos coinciden con la huella verificada de **1.025 especies base y 389 formas**. Puedes usar el catálogo guardado sin conexión. Si falla la descarga del primer uso, la aplicación muestra el error y puedes intentarlo de nuevo al seleccionar la ROM.

- La entrada 90 de `a/0/0/2` aporta los nombres internos. Los 649 primeros IDs base coinciden con la Pokédex Nacional. Entre los 376 restantes se comprobaron 349 coincidencias exactas tras normalizar y 27 abreviaturas que corresponden de forma única a identificadores sin asignar.
- `a/0/1/6` aporta el número de formas, los índices de registros alternativos y sus estadísticas, tipos y habilidades. En la v1.0.6 se usan estos campos y excepciones numéricas para conservar la selección de formas cuyas habilidades pueden cambiar. Se cotejaron las categorías numéricas de las 389 formas con el catálogo local anterior. Las formas se muestran con el nombre base y su número, y la puntuación de `Sirfetch'd` se lee de la ROM. [Registros de formas de PokéAPI](https://github.com/PokeAPI/pokeapi/blob/de6760be38b60a3024f1d9054330ff265f0dc619/data/v2/csv/pokemon_forms.csv).
- La versión del catálogo distingue los archivos generados desde la ROM de los generados con fuentes anteriores. Si el catálogo anterior aún existe, el randomizer lo reemplaza después de comprobar el nuevo.

## Comprobaciones de la compilación independiente

- Debug y Release compilaron sin avisos ni errores. Los metadatos de ambos binarios confirman que falta la clase `FileNameTable`, que no llevan recursos administrados incrustados y que las referencias de ensamblado son de Microsoft.
- El primer arranque generó un catálogo de 1.025 especies y 389 formas desde la ROM y PokéAPI. El siguiente arranque reutilizó el catálogo guardado sin descargar datos.
- Con todas las opciones activadas, las combinaciones probadas con STAB desactivado, al 30 % y al 100 % reprodujeron los SHA-256 de ROM de la versión anterior. Los registros tienen nuevas etiquetas de formas. Al repetir la misma configuración y semilla en la versión actual, la ROM y el registro volvieron a coincidir byte por byte.
- El verificador observó las 1.025 especies en encuentros salvajes normales entre dos semillas. Confirmó la conservación de niveles, tasas, evoluciones y registros de megaevoluciones y formas primigenias.
- El SHA-256 de la ROM original antes y después fue `E87E865701FF9380A9A8BCD995C28D79580B51D8E5050A38C5280B9C09DA2A2B`. Las verificaciones se realizaron sobre archivos y controles de Windows Forms, sin ejecutar melonDS.
- El modo progresivo asignó a las 1.025 especies pesos positivos en los 100 niveles. El total medio ponderado de estadísticas base subió de 400,88 a nivel 1 a 456,94 a nivel 100. La prueba progresiva con STAB al 30 % reprodujo el SHA-256 de la ROM de referencia. Dos ejecuciones con la misma semilla y configuración en la versión actual produjeron archivos iguales.
