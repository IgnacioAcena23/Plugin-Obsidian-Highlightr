# Highlightr (Plugin para Obsidian)

**Highlightr** es un plugin minimalista para Obsidian que facilita el resaltado de texto mediante códigos de color desde un menú contextual, la paleta de comandos o atajos de teclado, con soporte para múltiples estilos visuales y colores totalmente personalizables.

---

## ¿Qué puede hacer este plugin?

### 1. Resaltar texto de forma rápida

Puedes aplicar resaltados de color en el editor de Obsidian de tres maneras:

- **Menú contextual (clic derecho):**
  - **Highlight:** Abre un menú flotante junto al cursor con todos tus colores configurados e iconos de rotulador.
  - **Erase highlight:** Aparece cuando tienes texto seleccionado y elimina las etiquetas de resaltado de la selección.
- **Paleta de comandos (`Open Highlightr`):**
  - Abre el menú desplegable de colores directamente en la posición actual del cursor (el editor debe tener el foco).
- **Comandos individuales por color y atajos de teclado:**
  - Cada color configurado genera su propio comando en Obsidian (por ejemplo, `Yellow`, `Pink`, `Blue`, etc.), al que puedes asignarle un atajo de teclado personalizado desde la configuración de Obsidian.
- **Comandos individuales por color:**
  - Cada color configurado genera su propio comando en Obsidian (por ejemplo, `Yellow`, `Pink`, `Blue`, etc.).
  - Si ejecutas el comando con texto seleccionado, lo envuelve con la etiqueta `<mark>` correspondiente; si el texto seleccionado ya tiene ese resaltado, lo quita (comportamiento _toggle_). Si no hay texto seleccionado, inserta las etiquetas `<mark></mark>` y deja el cursor en su interior.
  - También incluye el comando **Remove highlight** para limpiar los resaltados (`<mark style="...">`, `<mark class="...">` y `</mark>`) de cualquier texto seleccionado.

---

### 2. Elegir el método de resaltado

### 2. Personalizar atajos de teclado para cada color

Puedes asignar **atajos de teclado personalizados a cada color** (tanto a los predeterminados como a los que tú crees), así como a **Open Highlightr** y **Remove highlight**:

1. Abre **Configuración** en Obsidian (`Ctrl + ,` o `Cmd + ,`).
2. Ve a la pestaña **Atajos de teclado** (*Hotkeys*).
3. Escribe `Highlightr` en el buscador para ver todos los comandos disponibles (por ejemplo, `Highlightr: Yellow`, `Highlightr: Pink`, `Highlightr: Open Highlightr`, `Highlightr: Remove highlight`, etc.).
4. Pulsa el icono de `+` junto al color deseado y presiona la combinación de teclas que quieras usar.

> **Tip:** Como cada color funciona como *toggle* cuando el texto ya está resaltado, puedes usar el mismo atajo para aplicar y quitar rápidamente un color específico sin abrir ningún menú.

---

### 3. Elegir el método de resaltado

En los ajustes del plugin (**Choose highlight method**) puedes elegir cómo se guarda el HTML del resaltado en tus notas Markdown:

- **`inline-styles` (predeterminado):** Inserta el color directamente en la etiqueta, por ejemplo:

  ```html
  <mark style="background: #FFF3A3A6;">texto resaltado</mark>
  ```

  _Ventaja:_ Tus notas conservan los colores al exportarlas o abrirlas fuera de Obsidian sin depender de hojas de estilo externas.
- **`css-classes`:** Usa clases CSS específicas por color, por ejemplo:

  ```html
  <mark class="hltr-yellow">texto resaltado</mark>
  ```

  El plugin genera dinámicamente las reglas CSS (`.hltr-<color>`) en Obsidian.
  _Ventaja:_ Es más limpio en el Markdown y más fácil de personalizar mediante _CSS snippets_.

---

### 3. Personalizar el estilo visual del resaltado

### 4. Personalizar el estilo visual del resaltado

Desde **Choose highlight style** puedes cambiar la apariencia de los resaltados en toda la aplicación (con vista previa incluida en los ajustes):

| Estilo                                  | Descripción                                                                                |
| :-------------------------------------- | :------------------------------------------------------------------------------------------ |
| **`none`** _(predeterminado)_ | Resaltado clásico estándar.                                                               |
| **`lowlight`**                  | Resaltado bajo que cubre únicamente la parte inferior del texto (estilo subrayado grueso). |
| **`floating`**                  | Línea de color flotante situada por debajo de la línea de texto.                          |
| **`rounded`**                   | Resaltado con esquinas redondeadas.                                                         |
| **`realistic`**                 | Resaltado con bordes orgánicos asimétricos que imitan el trazo de un marcador real.       |

_(Nota: Algunos temas de Obsidian pueden sobrescribir los estilos CSS del plugin)._

---

### 4. Gestionar, crear, reordenar y eliminar colores

### 5. Gestionar, crear, reordenar y eliminar colores

Highlightr incluye **9 colores predeterminados** (con transparencia `A6` en formato HEXA):

- **Pink:** `#FFB8EBA6`
- **Red:** `#FF5582A6`
- **Orange:** `#FFB86CA6`
- **Yellow:** `#FFF3A3A6`
- **Green:** `#BBFABBA6`
- **Cyan:** `#ABF7F7A6`
- **Blue:** `#ADCCFFA6`
- **Purple:** `#D2B3FFA6`
- **Grey:** `#CACFD9A6`

Además, en la sección **Choose highlight colors** puedes:

- **Crear colores nuevos:** Escribe un nombre (los espacios se convierten en guiones `-`), selecciona el tono y la opacidad con el selector de color integrado (**Pickr**, compatible con HEX/HEXA, RGBA y muestras guardadas) o escribe el código hexadecimal directamente, y pulsa el botón de guardar. Al crearlo, se generan automáticamente su icono, su regla CSS y su comando en Obsidian.
- **Reordenar colores:** Arrastra y suelta los elementos de la lista para cambiar el orden en que aparecen en el menú de resaltado.
- **Eliminar colores:** Usa el botón de papelera junto a cada color para eliminarlo junto con su comando asociado.
