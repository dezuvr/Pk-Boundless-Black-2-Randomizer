# Pk Boundless Black 2 Randomizer

Abre `PkBoundlessBlack2Randomizer.exe`, selecciona la ROM original de Boundless Black 2 v1.0.6 y elige un nombre de salida nuevo. Marca las opciones que quieras aplicar y pulsa **Generar ROM**. Dejar la semilla vacía genera una nueva. La aplicación muestra la semilla usada y guarda junto a la ROM un registro `.randomizer.txt` con la configuración, los SHA-256 y el resultado de cada casilla procesada.

La aplicación WinForms compila como proyecto separado en .NET Framework 4.8 con sus propios lectores NitroFS y NARC. El primer uso genera automáticamente el catálogo local desde la ROM y coteja la clasificación de las especies con PokéAPI. Los registros identifican las formas por nombre de especie e índice de forma. [Preparación local, procedencia y licencias](ProcedenciaYLicencias.md).

## Especies y semilla

Cada casilla de especie habilitada realiza una tirada independiente, con reposición, sobre el mismo conjunto de candidatos. En el modo estándar, todas las especies elegibles tienen la misma probabilidad. Con ambos filtros activados hay 1.025 candidatos. Desactivar legendarios excluye 71 y desactivar singulares excluye 23. Todas las tiradas escriben la especie base con forma cero. Los niveles, las tasas y la posición de cada casilla de encuentro se conservan. [Clasificación de PokeAPI](https://github.com/PokeAPI/pokeapi/blob/master/data/v2/csv/pokemon_species.csv)

La semilla se interpreta como texto, con distinción entre mayúsculas y minúsculas. Cada categoría usa HMAC-SHA-256 con contador y muestreo por rechazo. Se descartan valores del extremo que harían que algunos índices recibieran más resultados al calcular el resto. Dos ejecuciones con la misma semilla y configuración producen la misma ROM y el mismo registro. Semillas distintas pueden coincidir en una configuración con pocas tiradas, porque el número de resultados posibles es finito.

## Randomización progresiva por nivel

La opción viene desactivada. Al activarla, la probabilidad de cada especie se pondera con la suma de sus seis estadísticas base en la ROM original. A nivel 1 se favorecen las sumas bajas y a nivel 100 se favorecen las altas. El peso varía linealmente entre ambos extremos y siempre queda entre 1 y 4 en términos relativos. Los filtros de legendarios y singulares siguen determinando qué especies son elegibles.

La ponderación usa el nivel original en entrenadores, iniciales y regalos con nivel. Usa el punto medio entero del rango de niveles de los encuentros salvajes y los claros. Los encuentros estáticos con varios niveles conservan una misma especie elegida con el promedio de esos niveles. El huevo de regalo y los registros del PWT se sortean de manera uniforme porque los registros utilizados carecen de un nivel verificado. La opción afecta al sorteo de especies y queda identificada en el registro cuando está activa.

## Cobertura de las opciones

| Opción | Cobertura y comportamiento |
|---|---|
| Encuentros salvajes y claros | Las 7.576 casillas activas de las 219 tablas normales de `a/1/2/7` y 480 casillas de los 20 claros de `a/2/7/3`. Conserva tasas, niveles, bloques de estación y métodos inactivos. |
| Equipos de entrenadores | 3.727 Pokémon de 1.138 equipos de `a/0/9/2`, con sus líderes, rivales, Alto Mando y campeones. Incluye 996 registros del Pokémon World Tournament en `a/2/5/0`. Al sustituir una especie se usa su forma base y se liberan género y habilidad forzados. Los niveles y la estructura de los equipos se conservan. |
| Iniciales sorpresa | Las tres elecciones de Aspertia entregan una especie sorteada al nivel 5. Se actualizan el operando de selección y sus dos referencias al nombre en el script 854. Los retratos y gritos originales funcionan como el selector previo a la revelación. |
| Estáticos verificados | Cinco encuentros de los scripts 306, 364, 652, 1102 y 1168. Incluyen Musharna, Volcarona, Mandibuzz, Braviary y Haxorus. Las dos ramas de nivel de Volcarona comparten la misma tirada. |
| Regalos y entregas verificadas | Cinco entregas de los scripts 54, 526, 880 y 988. Incluyen el huevo de Happiny, la compra de Magikarp, Gible y Dratini de Floccesy y Eevee de Castelia. Se conservan niveles, formas base, precio, objetos y flags de entrega. Si el sustituto de Eevee carece de habilidad oculta, su ranura se elige de forma automática. |
| Habilidades | Ranuras existentes de especies base y formas alternativas con registro propio documentado. Usa habilidades que aparecen en la ROM original y conserva las dependientes de transformaciones. Los registros de megas, primigenias y formas de combate se conservan. |
| Movimientos | Movimientos aprendidos por nivel de las 1.025 especies base, ranuras explícitas de entrenadores y del PWT. Los candidatos tienen PP válidos y están presentes en listas de aprendizaje originales. Una ranura ofensiva conserva un movimiento ofensivo. Se preservan movimientos de campo, requisitos conocidos de evolución, los movimientos de tipo Hada de Eevee y Dragon Ascent para Rayquaza. |
| Objetos | Objetos equipados de entrenadores, del PWT, de especies salvajes y de claros ocultos. Cambia provisiones, bayas y objetos de combate comunes identificados en el banco de objetos. Conserva los objetos clave, piedras de megaevolución, objetos de evolución, MT, MO, entregas de historia y tablas de tiendas. |

Con **Movimientos de nivel y entrenadores** activo, la casilla **Favorecer movimientos STAB** permite aumentar el peso de los movimientos que coincidan con cualquiera de los tipos del Pokémon. El selector va de 0 % a 100 % en pasos de 5 % y empieza en 30 %. Ese valor da a cada movimiento STAB peso 1,3 y a cada otro movimiento elegible peso 1. Se aplica al aprendizaje por nivel y a los entrenadores, incluido el PWT, según la especie y forma que tenga el Pokémon en la salida. El porcentaje se incluye en el registro cuando se activa la casilla. El nombre de salida sugerido es `Boundless Black 2 RandomizadoStab.nds`.

Las habilidades ampliadas se leen en `a/0/1/6`. La ranura `i` usa el byte bajo `+0x18+i` y el byte alto `+0x35+i`, ambos con `i` de 0 a 2. Esta fórmula recuperó los IDs publicados para las especies y formas ordinarias cotejadas, incluidos Koffing con Neutralizing Gas (`256`) y Shiftry con Wind Rider (`274`). Los IDs de habilidades especiales de ciertas megas dependen de otras partes del juego. [Pokédex de magickappy](https://magickappy.github.io/boundless-black-2/docs/)

## Límites de compatibilidad

- La entrega de iniciales en `a/0/5/6` miembro 854 usa el opcode `0x10C` en `0x60D`, que lee la variable `0x8025`. Las tres ramas asignan esa variable sin cambiar el selector, y dejan los textos posteriores asociados al rival intactos. El archivo `a/2/0/2` contiene retratos y paletas específicos. Los píxeles y la paleta de los tres iniciales difieren de los de sus sprites de combate, por lo que faltan validar la conversión y la selección visual para todas las especies. [Configuración de Negro 2 en UPR ZX](https://github.com/Ajarmar/universal-pokemon-randomizer-zx/blob/master/src/com/dabomstew/pkrandom/config/gen5_offsets.ini#L219-L225)
- Los estáticos y regalos se limitan a un conjunto con comandos y operandos comprobados. Los offsets de Negro 2 original fallan para varios eventos del hack. Otros eventos comprueban especies concretas, como Latias después de llevar a Latios o Regigigas con los tres Regis. Hay que validar esas dependencias antes de ampliar su cobertura, incluidos los encuentros de Warp Ride. Los gráficos y llamadas de presentación de los estáticos auditados se conservan. [Guía de encuentros de magickappy](https://magickappy.github.io/boundless-black-2/docs/)
- Los 53 miembros finales de `a/0/9/2` siguen sin una cabecera correspondiente. Leídos con el formato de equipo producen especies y formas inválidas, por ejemplo `0x1919/0x1919` en el miembro 1272. Los registros verificados del PWT se editan por separado, con campos de especie en `+0x00`, movimientos en `+0x02–0x09`, objeto en `+0x0C` y forma en `+0x0E`. [Formatos de datos de pokebw2](https://github.com/fuddlesworth/pokebw2/blob/main/docs/data.md)
- Los índices derivados de hábitat y Pokédex conservan los datos originales. Queda por comprobar cómo se reflejan los encuentros nuevos en DexNav. Las ROM generadas se han verificado a nivel de datos. El comportamiento en el juego queda pendiente de prueba manual en melonDS.
- Las tablas y reglas de megaevolución se conservan. Un entrenador cuya especie cambie libremente puede seguir llevando su piedra original aunque esta sea incompatible con la especie sorteada. Forzar una especie compatible reduciría el conjunto de candidatos de esa casilla.

## Verificación

La aplicación abre la entrada en modo de solo lectura y exige su SHA-256 exacto. Escribe una copia temporal, relee cada byte y lo compara con el original más los cambios previstos. Vuelve a verificar el SHA-256 original antes de publicar la nueva ROM. Solo admite modificaciones de tamaño constante. Los offsets FNT y FAT, mapas, sprites y demás archivos ajenos a la operación se conservan. Rechaza una ROM ya randomizada como entrada y las salidas existentes.

El verificador compila el proyecto del randomizer en Debug y Release, genera las ROM de comprobación en `obj` y las retira al terminar. Comprueba los campos de los encuentros, los niveles, la integridad de las evoluciones, los registros de megaevolución y los offsets exactos de los scripts. Las semillas `BB2 verification A` y `BB2 verification B` produjeron copias distintas y entre ambas aparecieron las 1.025 especies en casillas normales. La repetición de `BB2 verification A` produjo una copia y un registro idénticos. Con ambos filtros desactivados se verificó un conjunto de 931 especies.

```powershell
.\Tools\Verify-Randomizer.ps1 -Catalog '.\bin\Randomizer\Release\BoundlessBlack2Species.json'
```

| Comprobación | SHA-256 |
|---|---|
| ROM original antes y después | `E87E865701FF9380A9A8BCD995C28D79580B51D8E5050A38C5280B9C09DA2A2B` |
| Todas las opciones con `BB2 verification A` | `0C57C8AFA4D07DA600279EF79064EAD8F4A14ACD579DF8E7CCCAA9F0BC8C72C8` |
| Todas las opciones con `BB2 verification B` | `F63BE3B1501A6E9994DDBD57ADA7EB9421FAB500887DD87EE1993B8AFA0961EE` |

Los formatos de partida están en el [informe de la segunda fase](BoundlessBlack2Phase2.md).
