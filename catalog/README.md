# Catálogo de El Bunker

Datos de los items (comida, bebidas, juegos de mesa y videojuegos) en JSON, listos para importar a Firestore.

| Archivo | Contenido |
|---|---|
| `food.json` | Comida |
| `beverages.json` | Bebidas |
| `boardgames.json` | Juegos de mesa |
| `videogames.json` | Videojuegos |
| `local/*.json` | Items de "Fuera de carta". Se importan a Firestore pero **no se suben a git** (carpeta ignorada). Cada item lleva `"secret": true` |

## Cómo se usa

```
node scripts/import-catalog.js --validar              # solo comprueba los archivos, no necesita clave
node scripts/import-catalog.js clave.json             # importa (crea o actualiza)
node scripts/import-catalog.js clave.json --sin-local # importa sin Fuera de carta
node scripts/import-catalog.js clave.json --borrar    # borra de Firestore los items del catálogo
```

Importar de nuevo actualiza los items existentes (conserva `createdAt`) y no toca valoraciones ni notas. No borra los items que ya no estén en el catálogo: el script los lista al final.

## Campos de un item

- Comunes: `id` (estable, en minúsculas y con guiones; prefijos `bg-`, `vg-`, `bev-`, `food-`), `name`, `category`, `description`, `tags`, `availability` (`ready`, `quick`, `planned`), `kind` (`consume`, `prepare`, `play`) y `details`. Opcionales: `active` (por defecto `true`) e `image`.
- **Foto:** si no hay `image`, se usa `/images/items/<id>.webp` cuando ese archivo existe en `public/images/items/`.
- **Foto por versión (comida):** cada variante puede tener su propia foto, que se enlaza sola si existe `/images/items/<id-del-plato>--<id-de-la-version>.webp` (por ejemplo `food-mugcake--doble-kinder.webp`; el original va en `assets-src/images/comida/` con ese mismo nombre). La ficha cambia la foto al cambiar de versión y, si una versión no tiene la suya, muestra la del plato. En las tarjetas de la lista sale siempre la del plato. Con `"variantPhotos": true` en el plato (comida, más de una versión) o en cuanto alguna versión tiene foto, la ficha muestra la foto con flechas, nombre de la versión y puntos, y se puede deslizar; sin eso, las versiones salen como pastillas. `variantPhotos` sirve para activar ese modo antes de tener las fotos.
- **Raciones en comida:** los números de `ingredients` que deben recalcularse con el control "Ingredientes para N personas" van entre llaves. Formatos: `{250} g de edamames` (medida: sin fracciones), `{1-2}` (rango), y `{1|huevo|huevos}` (contable: singular y plural tras el número; admite medios y cuartos, "1½ huevos"). Ejemplo: `{1|huevo|huevos} ({50} g)`. Cuarto campo opcional del contable: `+` (por ejemplo `{3|huevo|huevos|+}` o `{1|pizca|pizcas|+}`) para lo que no admite fracciones: redondea siempre hacia arriba a un entero (3 huevos para 2 personas dan 2 con 1 persona, 5 con 3 y 8 con 5). La base es `details.servings`, que es obligatorio si hay llaves; una versión con otra cantidad de raciones (por ejemplo, la que lleva 3 plátanos y es para 2) puede llevar su propio `servings` (entero), que sustituye al del plato mientras esa versión está activa. Si el usuario no ha tocado el control, al cambiar de versión se muestra el `servings` de la nueva; si lo ha cambiado, se mantiene su número. Lo que no lleva llaves no cambia ("un chorrito de aceite"). Los pasos no se recalculan. Sin ninguna llave en los ingredientes, la ficha no muestra el control. Las casillas de ingredientes salen siempre en comida.
- **Tiempo en comida:** `details.preparationTime` es el tiempo total hasta poder comerlo, incluidas las esperas (nevera, congelador, remojo). Si depende de cómo lo prefieras, `details.preparationTimeMax` (opcional, mayor que `preparationTime`) lo convierte en un rango: la app muestra "40 min – 8 h" y el filtro por tiempo usa el mínimo. La explicación de cada tiempo va en los `tips`. En comida, la etiqueta de `availability` solo se muestra en las excepciones, `ready` ("Ahora mismo") y `planned` ("Requiere previsión"); `quick` ("Unos minutos") es lo normal y no se muestra, aunque sigue funcionando como filtro. El filtro "Unos minutos" de la lista excluye lo que tarda más de 30 min.
- **Vegetariano y vegano (comida):** `details.vegetarian` es obligatorio (`true` o `false`). `details.vegan: true` es opcional y exige `vegetarian: true`; la ficha muestra "🌱 Vegano" en lugar de "🌱 Vegetariano". Solo se marca vegano un plato que lo es en todas sus versiones; si lo es una sola versión, se dice en su `description`.
- Los `toppings` salen como una línea de texto cuando el plato tiene ingredientes; en un plato que solo tiene toppings (Cereales con extras) salen como lista visible.
- Para preparar: `ingredients`, `steps`, `toppings`, `tips` (listas de texto) y `variants` (`id`, `name`, y opcionalmente `description`, `ingredients`, `steps`, `tips` y `servings`). Los `tips` de una versión salen en el recuadro de trucos antes que los del plato.
- **Videojuegos:** `details.platforms` admite `PS1`, `PS2`, `SNES`, `Wii`, `Switch` y `Móvil` (juegos que se juegan con el teléfono, sean de navegador o de app; su carátula va en `assets-src/images/videojuegos/Movil/`). `link` (opcional, solo videojuegos, debe empezar por `https://`) añade a la ficha el botón "Jugar ↗" que abre esa dirección en otra pestaña; se usa en los juegos que se juegan en el navegador.
- Bebidas: `serveTip` (cómo tomarla) y `pairsWith` (ids de otros items).
- **Ficha de té o infusión con cantidades que se recalculan** (sustituye a `serveTip`, `ingredients` y `steps` del item). Se activa cuando las `variants` llevan `recipe`; el orden de las variantes es el orden en pantalla (la recomendada, primero). Campos del item: `contains` (ingredientes de la mezcla, texto), `recommend` (frase de "Te recomiendo", con marcadores), y opcionales `pairing` (para acompañar), `tuning` (para ajustar), `warning` (precaución, caja visible) y `noPlant` (por qué no se recomienda con bebida vegetal). Campos de cada variante: `recipe`, `steps` (con marcadores) y opcionales `plantDrinks`, `sweeteners` y `tip`.
  - `recipe`: `tea` (`{ "g": 2.4 }`, o `{ "units": 1, "noun": "pirámide" }` para bolsitas; `label` cambia el nombre en la lista; por defecto "Té", o "Infusión" en las infusiones), `water` (ml, 0 si no lleva), `plant` (`{ "ml": 30, "kind": "almendra barista" }`) y `fixed: true` si no debe recalcularse (matcha tradicional). La base de la receta es agua más bebida vegetal (240 ml por defecto en pantalla); las bolsitas salen enteras (mínimo 1).
  - Marcadores en `steps` y `recommend`: `{tea}`, `{water}` y `{plant}`; ya llevan su unidad ("2,1 g", "210 ml", "1 pirámide"). Ejemplo: "Calentar {water} de agua a 95 °C."
  - `plantDrinks`: `{ "name", "level", "ml" (número o [mínimo, máximo]), "note" }`. `sweeteners`: `{ "name", "level", "amount": { "unit": "g" | "ml" | "gota", "value" }, "note" }`. Niveles (`level`): `top` (Muy recomendable), `good` (Recomendable), `ok` (Aceptable), `experimental` (Experimental) y `no` (Desaconsejada); se muestran ordenados así.
- `details.bestBefore` es una fecha `AAAA-MM-DD` (el último día del mes de la etiqueta); `bestBeforeEstimated: true` si no viene en el envase.
- Los campos que empiezan por `_` (por ejemplo `_pending`) no se importan: son notas de trabajo, y `--validar` las lista.

Los detalles de cada categoría están en `scripts/import-catalog.js` (valores permitidos).
