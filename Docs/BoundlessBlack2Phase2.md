# Datos internos de Boundless Black 2 v1.0.6

La lectura directa de NitroFS permite modificar encuentros sin que el editor cargue sprites, modelos de mapas o animaciones. `Boundless Black 2 Test.nds` sustituye a Patrat por Lechonk en la primera casilla de hierba normal de la Ruta 19. La comparación de las dos ROM de 512 MiB encontró un solo byte distinto.

## Acceso y reconstrucción

`NitroRom` resuelve la ruta interna con la tabla de nombres FNT y localiza el intervalo del archivo en la FAT de la ROM. `NitroArchive` valida los bloques `BTAF`, `BTNF` y `GMIF`, y extrae miembros por sus intervalos. Los índices de esta documentación empiezan en cero.

La reconstrucción copia el NARC tal como está y sustituye un miembro de la misma longitud. Conserva la cabecera, los offsets, el relleno, los huecos y el orden físico. La reinserción del miembro 128 sin editar produjo un NARC idéntico. Al reinsertar el miembro editado en una copia de la ROM, la FAT, FNT, ejecutables, overlays y todos los demás datos quedaron verificados byte a byte. Los cambios de longitud siguen pendientes de validación.

## Archivos identificados

| Ruta | ID FAT | Contenido observado |
|---|---:|---|
| `a/0/0/2` | 349 | Texto general. Miembro 90 con 1.086 nombres indexados por ID interno, 109 con nombres de zonas, 374 con nombres de habilidades, 382 con nombres de entrenadores y 483 con variantes del texto de especies. |
| `a/0/0/3` | 350 | Texto de historia. La zona de la selección inicial referencia el miembro 169. |
| `a/0/1/2` | 359 | Cabeceras de zona. El único miembro contiene 1.268 registros de 48 bytes. |
| `a/0/1/6` | 363 | Datos de especies y formas. Tiene 1.546 miembros de 76 bytes y una tabla especial de 2.172 bytes en el miembro 709. |
| `a/0/1/8` | 365 | Movimientos por nivel. Tiene 1.547 miembros. En Lechonk se verificaron pares `movimiento:u16, nivel:u16`. |
| `a/0/1/9` | 366 | Evoluciones. Tiene 1.547 miembros de 42 bytes, con siete registros de seis bytes según el lector del editor. |
| `a/0/5/6` | 403 | Scripts. El miembro 854 almacena los IDs de la selección inicial de Aspertia. |
| `a/0/9/1` | 438 | 1.272 cabeceras de entrenador. El miembro 0 tiene 16 bytes y los demás tienen 20. |
| `a/0/9/2` | 439 | 1.325 miembros. Los primeros 1.272 se emparejan por índice con las cabeceras. |
| `a/1/2/7` | 474 | 219 tablas de encuentros salvajes. Hay 190 tablas de 232 bytes y 29 de 928 bytes. |
| `a/2/0/2` | 549 | 42 miembros. Es la ruta de los gráficos de selección inicial en Negro 2 según UPR ZX. La correspondencia de sus gráficos en el hack queda pendiente. |

## Encuentros salvajes

La zona 437 de `a/0/1/2` enlaza el miembro 128 de encuentros en `+0x14` y el nombre 124, «Route 19», en `+0x1A`. La zona 446 enlaza el miembro 129 con «Route 20». La Ruta 19 tiene un solo bloque compartido entre estaciones. Las tablas de 928 bytes contienen cuatro bloques consecutivos de 232 bytes.

Cada bloque empieza con siete bytes de tasa por método y un octavo byte que se conserva. A partir de `+0x08` hay 56 casillas de cuatro bytes. Los tres primeros métodos tienen 12 casillas cada uno (hierba normal, oscura y agitada). Surf, surf en remolinos, pesca y pesca en remolinos tienen cinco cada uno. Cada casilla contiene `especie_y_forma:u16`, `nivel_mínimo:u8` y `nivel_máximo:u8`.

- El entero little-endian se decodifica como `especie = valor & 0x07FF` y `forma = valor >> 11`. Conviene leerlo como `ushort`. El lector original convierte el valor a `short` antes de separar las formas.
- Las probabilidades corresponden a la posición. En hierba normal son 20, 20, 10, 10, 10, 10, 5, 5, 4, 4, 1 y 1 por ciento. Para cambiar una sola casilla se modifica su palabra en el sitio original. `EncounterEntry.ApplyData` del editor agrupa y vuelve a ordenar las casillas.
- Se comprobaron 7.576 casillas activas contra el catálogo interno. Incluyen 566 apariciones de especies de novena generación y 276 casillas con número de forma distinto de cero.
- La prueba cubre la aparición salvaje. La actualización de datos derivados de la Pokédex y la forma en que el DexNav refleja el cambio quedan pendientes de comprobar. [Guía de magickappy](https://magickappy.github.io/boundless-black-2/docs/#route-19)

## Especies, formas y megaevoluciones

El catálogo JSON de la copia local vincula las 1.025 especies base con su ID interno, Pokédex Nacional y generación. Las generaciones 1 a 5 ocupan los IDs `1–649` y coinciden con la Pokédex Nacional. Las generaciones 6 a 9 se intercalan en `710–1085`. El ID 0 es un marcador vacío. El intervalo `650–709` incluye huevos, datos de Pokéstar, filas de formas y la tabla especial del miembro 709. [Datos de generaciones de PokeAPI](https://github.com/PokeAPI/pokeapi/blob/master/data/v2/csv/pokemon_species.csv)

En un registro personal de 76 bytes, `+0x00–0x05` contiene PS, ataque, defensa, velocidad, ataque especial y defensa especial. Los tipos están en `+0x06–0x07`. El `u16` en `+0x1C` indica el primer registro de forma alternativa y el byte `+0x20` cuenta las formas incluida la base. Con un puntero distinto de cero, la forma `f > 0` usa el registro `puntero + f - 1`. Un puntero cero indica que las formas declaradas comparten el registro personal de la base. El índice personal se utiliza para consultar estadísticas y el ID de especie más número de forma identifica al Pokémon en un encuentro o equipo.

Se cotejaron las estadísticas y los tipos de las 1.317 entradas de la guía de magickappy con sus correspondientes registros de la ROM. El catálogo distingue 147 formas, 129 megas (incluidas las variantes Gigantamax que el hack trata como megas), 4 primigenias y 12 formas de combate documentadas. La tabla personal declara 97 formas adicionales cuya categoría se registra como `unclassified`. En total hay 389 números de forma distintos de cero, de los que 347 tienen un registro personal propio. Los 29 nombres abreviados o con glifos propios del juego se reconciliaron mediante los IDs de la guía. El JSON conserva el nombre interno cuando difiere del nombre documentado. [Pokédex de magickappy](https://magickappy.github.io/boundless-black-2/docs/)

| Pokémon | Pokédex Nacional | ID interno | Forma | Registro personal |
|---|---:|---:|---:|---:|
| Patrat | 504 | 504 | 0 | 504 |
| Froakie | 656 | 710 | 0 | 710 |
| Cutiefly | 742 | 721 | 0 | 721 |
| Skwovet | 819 | 725 | 0 | 725 |
| Lechonk | 915 | 760 | 0 | 760 |
| Sprigatito | 906 | 991 | 0 | 991 |
| Pecharunt | 1025 | 1085 | 0 | 1085 |
| Wooper de Paldea | 194 | 194 | 1 | 1309 |
| Zigzagoon de Galar | 263 | 263 | 1 | 1323 |
| Mega Charizard X | 6 | 6 | 1 | 1224 |
| Mega Charizard Y | 6 | 6 | 2 | 1225 |
| Charizard Gigantamax | 6 | 6 | 3 | 1226 |

El banco de habilidades tiene IDs hasta 413. Los tres bytes `+0x18–0x1A` del registro personal que expone Frost no bastan para identificar todas las habilidades del hack. Por ejemplo, el registro base de Koffing contiene `1A 00 01` en esos offsets y la guía le atribuye la habilidad 256, Neutralizing Gas. La codificación ampliada queda pendiente de localizar antes de modificar habilidades. [Pokédex de magickappy](https://magickappy.github.io/boundless-black-2/docs/)

## Iniciales

La zona 427 de Aspertia referencia el script 854 de `a/0/5/6`. Su miembro mide 8.232 bytes y almacena tres referencias `u16` para cada inicial. La primera asigna el ID a la variable `0x8025` y las dos siguientes lo usan para los textos del script. Las posiciones se verificaron con los opcodes `0x28` y `0x57` y están desplazadas 12 bytes respecto a las de Negro 2 de UPR ZX. [Configuración de Negro 2 en UPR ZX](https://github.com/Ajarmar/universal-pokemon-randomizer-zx/blob/master/src/com/dabomstew/pkrandom/config/gen5_offsets.ini#L219-L225)

| Inicial | ID | Posiciones dentro del miembro 854 |
|---|---:|---|
| Snivy | 495 | `0x597`, `0x59C`, `0x5A1` |
| Tepig | 498 | `0x5CC`, `0x5D1`, `0x5D6` |
| Oshawott | 501 | `0x5EE`, `0x5F3`, `0x5F8` |

El overlay ARM9 316 contiene la misma terna de IDs para los gritos en `0x2C14` tras descomprimirlo con BLZ. Para habilitar una futura edición de iniciales faltan verificar los gráficos del selector y las demás referencias de historia y rival. UPR ZX proporciona puntos de partida para esas dependencias. [Implementación de iniciales en UPR ZX](https://github.com/Ajarmar/universal-pokemon-randomizer-zx/blob/master/src/com/dabomstew/pkrandom/romhandlers/Gen5RomHandler.java#L841-L951)

## Entrenadores

El byte `+0x00` de la cabecera contiene los flags de equipo y `+0x03` la cantidad de Pokémon. El bit 0 añade cuatro movimientos `u16` por Pokémon y el bit 1 añade un objeto equipado `u16` antes de los movimientos. El tramo fijo mide ocho bytes. La especie es un `u16` en `+0x04`, la forma otro `u16` en `+0x06` y el nivel está en `+0x02`. La longitud de cada miembro correspondiente se verificó con `cantidad × (8 + 8 si hay movimientos + 2 si hay objeto)`.

Se validaron 1.138 equipos con 3.727 Pokémon, incluidas 210 apariciones de especies de novena generación y 51 Pokémon de forma distinta de cero. Las 134 cabeceras sin equipo corresponden a miembros de seis bytes. Los 53 miembros finales, `1272–1324`, carecen de cabecera emparejada y no encajan en el formato de equipo con movimientos de 16 bytes por Pokémon. Deben conservarse hasta identificar su función.

Los datos de entrenador también ayudan a distinguir las transformaciones en combate de las formas iniciales. Harmony (`198`), Red (`834`) y Leon (`859`) tienen a Charizard `6/0` con las piedras `661` (Y), `643` (X) y `854` (G), respectivamente.

## Prueba de la Ruta 19

La prueba usa el miembro `128` de `a/1/2/7`, primera casilla de hierba normal. Patrat (`504/0`) se sustituye por Lechonk (`760/0`, número nacional `915`). Lechonk tiene registro personal y movimientos propios y aparece en una casilla de hierba activa de la Ruta 20 de la ROM original. La casilla modificada conserva el rango de nivel 2–3 y el peso del 20 %.

La palabra `F8 01` pasa a `F8 02` en el offset de ROM `0x0ED849B4`. La única diferencia en los 536.870.912 bytes está en `0x0ED849B5`, de `01` a `02`. Se reabrió la copia y se comprobó el miembro 128 directamente. `fc.exe /b` confirmó la misma diferencia de forma independiente.

| Archivo | SHA-256 |
|---|---|
| `Boundless Black 2 v1.0.6.nds`, antes y después | `E87E865701FF9380A9A8BCD995C28D79580B51D8E5050A38C5280B9C09DA2A2B` |
| `Boundless Black 2 Test.nds` | `CBFA8077BBBDDA8AA77C8CA85D10F408E61D34D11344A93EA91DD20FA3804394` |

En melonDS, abre la copia y busca a Lechonk de nivel 2–3 en la hierba normal al entrar en la Ruta 19. La comprobación de la aparición en el juego queda pendiente de esa prueba manual.

Para reproducir el archivo con un nombre de salida nuevo, ejecuta este comando desde la raíz de la copia local de la solución.

```powershell
.\Tools\Build-Route19Test.ps1 -Output '.\Boundless Black 2 Test nueva.nds'
```

El script compila con MSBuild de Visual Studio, valida el SHA-256 de la entrada, crea y verifica una copia temporal y publica la salida solo tras comprobar la diferencia binaria. Rechaza una ruta de salida existente.
