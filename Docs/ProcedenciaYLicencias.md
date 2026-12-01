# Procedencia, licencias y preparación local

**Pk Boundless Black 2 Randomizer v1.0.0** · desarrollador **dezuvr** · **Pokémon Boundless Black 2 v1.0.6**

## Componentes

| Componente | Procedencia y condiciones |
|---|---|
| Randomizer, interfaz, semilla, STAB, validación y herramientas propias | Código desarrollado para el proyecto de dezuvr. No se asigna una licencia nueva en esta revisión. |
| `NitroFileIndex.cs` | Lector FNT propio implementado a partir de la descripción pública de GBATEK. Resuelve cada ruta recorriendo sus componentes en la FNT, comprueba los límites de las entradas y valida el parentesco de los directorios recorridos. No incorpora código de la referencia. [GBATEK, NitroROM y NitroARC](https://mgba-emu.github.io/gbatek/#ds-cartridge-nitrorom-and-nitroarc-file-systems). |
| `NitroRom.cs` | Acceso a los intervalos FAT y a los miembros NARC desarrollado para el randomizer. La comparación con los lectores de FrostFalcon no identificó código reutilizado en este archivo. Usa el nuevo lector FNT y conserva las comprobaciones y la escritura de longitud constante. |
| Frost's Ultimate Gen 5 Editor v6.0.0 | **FrostFalcon** desarrolló el editor que fue la base técnica inicial. El editor local conserva sus archivos y créditos. La compilación independiente excluye su `FileNameTable.cs`, sus ensamblados, sus recursos y sus paquetes. La publicación del código del editor original sigue pendiente de autorización. [Proyecto original](https://github.com/FrostFalcon/FrostsGen5Editor) · [Versión 6.0.0](https://github.com/FrostFalcon/FrostsGen5Editor/releases/tag/6.0.0). |
| .NET Framework 4.8 y Windows Forms | Bibliotecas de Microsoft instaladas en Windows, incluido `System.Net.Http` para descargar las fuentes del catálogo. El ZIP no empaqueta DLL del runtime. El proyecto no requiere paquetes NuGet. [Runtime oficial y Developer Pack](https://dotnet.microsoft.com/es-es/download/dotnet-framework/net48). |
| ROM y guía de Boundless Black 2 | **magickappy** creó el hack. La ROM que aporta el usuario contiene los registros personales y los punteros a formas alternativas. La aplicación lee la guía publicada por su autor a través de GitHub para consultar nombres, números de Pokédex y categorías. El acceso a la guía pública se limita al uso a través del servicio y a la generación local. El catálogo combinado queda fuera de la distribución. [Proyecto de magickappy](https://github.com/magickappy/boundless-black-2) · [Términos de GitHub sobre contenido público](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#5-license-grant-to-other-users). |
| `pokemon_species.csv` | Datos de PokéAPI para generación y clasificación de legendarios y singulares. PokéAPI publica su trabajo bajo BSD-3-Clause, que exige conservar sus avisos y condiciones al redistribuir material cubierto. La aplicación consulta el CSV en GitHub para uso local. [Licencia de PokéAPI](https://github.com/PokeAPI/pokeapi/blob/de6760be38b60a3024f1d9054330ff265f0dc619/LICENSE.md). |

El ZIP contiene únicamente el ejecutable independiente. La ROM, el HTML, el CSV, el catálogo generado y las partidas guardadas quedan fuera de la distribución. La autorización para redistribuir el catálogo combinado sigue sin confirmarse. El proyecto es independiente, no oficial y sin ánimo de lucro, y los derechos originales pertenecen a sus respectivos propietarios.

## Preparación automática del catálogo

Extrae el ZIP en una carpeta con permisos de escritura. Abre el ejecutable y selecciona tu ROM original de Boundless Black 2 **v1.0.6**. El programa comprueba su SHA-256 y abre la ROM en modo de solo lectura. Si falta un catálogo válido, descarga dos revisiones concretas de GitHub y verifica el SHA-256 de cada archivo antes de leerlo. El proceso no envía la ROM ni la configuración de randomización. [HTML de magickappy](https://raw.githubusercontent.com/magickappy/boundless-black-2/9b0e1ab6ce87bff82e5a2ad78eaa3676af79acfd/docs/index.html) · [CSV de PokéAPI](https://raw.githubusercontent.com/PokeAPI/pokeapi/de6760be38b60a3024f1d9054330ff265f0dc619/data/v2/csv/pokemon_species.csv).

La aplicación guarda `BoundlessBlack2Species.json` junto al ejecutable cuando los datos coinciden con la huella verificada de **1.025 especies base y 389 formas**. Puedes usar el catálogo guardado sin conexión. Si falla la descarga del primer uso, la aplicación muestra el error y puedes intentarlo de nuevo al seleccionar la ROM.

## Comprobaciones de la compilación independiente

- Debug y Release compilaron sin avisos ni errores. Los metadatos de ambos binarios confirman que falta la clase `FileNameTable`, que no llevan recursos administrados incrustados y que las referencias de ensamblado son de Microsoft.
- Con todas las opciones de randomización activadas, tres combinaciones de semilla, filtros y STAB produjeron los mismos SHA-256 de ROM y registro que la compilación anterior. Se comprobó STAB desactivado, al 30 % y al 100 %. La repetición de la semilla con STAB al 30 % volvió a dar los mismos SHA-256.
- El verificador observó las 1.025 especies en encuentros salvajes normales entre dos semillas. Confirmó la conservación de niveles, tasas, evoluciones y registros de megaevoluciones y formas primigenias.
- El SHA-256 de la ROM original antes y después fue `E87E865701FF9380A9A8BCD995C28D79580B51D8E5050A38C5280B9C09DA2A2B`. Las verificaciones se realizaron sobre archivos y controles de Windows Forms, sin ejecutar melonDS.
