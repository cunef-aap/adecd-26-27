# Hojas de problemas, ejercicios de examen y cuadernos

## Estado actual

`problemas/` publica las hojas 1 a 6; sus solucionarios son privados. Los exámenes vigentes
son `evaluacion/parcial-01-propuesta.qmd` y `evaluacion/final-ordinaria.qmd`, cada uno con
su solucionario. El banco por capítulos y los antiguos ejercicios tipo examen, escritos
contra una estructura de dieciséis capítulos, se retiraron el 3 de diciembre de 2026 a
`../trash/limpieza-2026-12-03/`.

**Todo lo que se enlace tiene que estar listado en `_quarto.yml`.** Un fichero enlazado y no
listado no se renderiza: Quarto lo copia como `.qmd` al directorio de salida y el enlace
descarga el fuente. Por eso los esqueletos se listan aunque estén vacíos.

## Hoja de problemas

**Una hoja por capítulo**, no una por semana. Un capítulo suele ocupar dos semanas y su hoja
se reparte entre las dos sesiones de problemas. La numeración es directa: `hoja-NN`
corresponde al capítulo NN. Cada hoja tiene **dos ficheros**: los enunciados y la versión
resuelta.

    problemas/hoja-02.qmd              enunciados del capítulo 2
    problemas/hoja-02-soluciones.qmd   los mismos enunciados, cada uno con su ::: {.sol}

Los dos se publican, listados en `_quarto.yml` bajo la parte "Hojas de problemas". Para no
publicar las soluciones basta con comentar sus líneas ahí y quitar el enlace del pie de cada
hoja.

El enunciado se duplica a propósito. Con una decena de ejercicios por hoja es más robusto
que un include compartido, que obligaría a separar cada solución de su enunciado. La
solución resuelta se genera desde la hoja con el ayudante de la skill, de modo que las dos
versiones no se desincronizan mientras se edite solo la de enunciados.

### Los ejercicios vienen de dos sitios

- Los que ya están **planteados en el capítulo**, en el punto del texto que los motiva. Se
  recogen en la hoja tal cual, con el identificador de la hoja.
- Los que existen **solo en la hoja**: conceptuales, cálculo a mano, código con errores y
  completar código.

Los del capítulo se quedan también en el capítulo: el hilo los necesita ahí.

### Bloques

| Sección | Bloque de examen | Contenido |
|---|---|---|
| `## 1. Conceptual` | A | respuesta breve, tres o cuatro frases por apartado |
| `## 2. Demostración` | B | resultados del índice de resultados |
| `## 3. Cálculo a mano` | C | números redondos, sin calculadora |
| `## 4. Encuentra los errores` | D | fragmento con tres errores conceptuales |
| `## 5. Completar código` | laboratorio | huecos numerados `# (1)`, `# (2)`, ... |
| `## 6. Ampliación` | fuera | opcional |

Un bloque puede llevar **más de un ejercicio**. Los cuatro primeros son los que entrenan el
examen.

### Enunciado y solución

    ::: {#exr-h3-conceptual}
    a. **Explica** por qué ...
    b. **Razona** qué cambia si ...
    :::

    ::: {.sol}
    a. ...
    :::

- Identificadores `#exr-hN-slug`, con **N el número de hoja, que es el del capítulo**.
- Verbos del banco en negrita: **Razona**, **Explica**, **Analiza**, **Define**,
  **Demuestra**, **Calcula**, **Compara**, **Identifica**, **Corrige**.
- Persona: tú.
- La solución cita los resultados del capítulo con `@`. Una solución que no cita ninguno
  indica que el ejercicio no está anclado al material.
- Los números de los cálculos a mano se comprueban ejecutándolos antes de escribir la
  solución. Nunca se publican sin verificar.

### Cómo se escribe una solución

Dos reglas suyas, de agosto de 2026, después de leer el solucionario de la hoja 1 y
encontrárselo con 380 palabras y seis citas por ejercicio.

**Al grano, telegráfico o casi.** Entre 60 y 110 palabras por solución, y menos si el
ejercicio es de cálculo. El profesor la lee en clase mientras corrige en la pizarra, así que
una solución larga no se puede usar. Se conservan la respuesta de cada apartado, todos los
números y el paso de álgebra que hace falta para creerse el resultado. Se van la
reformulación del enunciado, las transiciones, los "obsérvese que", los matices de segundo
orden, las comprobaciones alternativas y las moralejas. Valen las frases sin verbo y las
listas. Los bloques de código no se recortan: son lo que se proyecta.

**Como máximo una cita `@etiqueta` por solución.** Renderizadas salen como "de
Definición 1.4" o "por Teorema 1.3", un número sin nombre que obliga a ir a buscarlo. Se
cita solo cuando el resultado citado **es** la respuesta; muchas soluciones se quedan con
cero. Todo lo demás se nombra en prosa: "por interpolación exacta", "por la propiedad de
escala de la normal", "es sobreajuste". El nombre informa, el número no.

Las dos reglas valen también para las soluciones que van dentro de un capítulo y para las de
`evaluacion/`.

### Bloque D

Fragmento en ` ```python ` **sin llaves**, de modo que no se ejecuta. Exactamente **tres**
errores conceptuales, no de sintaxis. Puede llamar a funciones inexistentes
(`cargar_datos()`). La solución los numera con el título en negrita y la consecuencia; los
defectos menores van aparte, en cursiva y entre paréntesis.

### Bloque de completar código

Huecos marcados con `...` y un comentario numerado al final de la línea. La solución da el
bloque completo y añade al menos un apartado que pida razonar sobre el diseño, no solo
rellenar.

## Exámenes

El modelo es el parcial y el final de `evaluacion/`. El enunciado lleva cada ejercicio en
un `::: {#exr-...}` con su puntuación total en negrita y la de cada apartado al final del
apartado. El solucionario, en un fichero aparte con el sufijo `-soluciones`, empieza con una
tabla de diseño (contenido, tema, puntos, minutos y hoja de referencia) y da, después de cada
`::: {.sol}`, unos **Criterios de corrección** con el reparto de puntos por resultado.
Los PDF se generan con `evaluacion/impresion-parcial-01/genera.py` y
`evaluacion/impresion-final/genera.py`, con `--soluciones` para la copia del profesor.

El bloque B sale de los resultados que los capítulos demuestran como exigibles; las
demostraciones plegadas como no exigibles no se piden.

## Los cuadernos van completos

**Decidido en agosto de 2026: los cuadernos de los capítulos llevan el código entero**, el
mismo que los apuntes. Antes el perfil `notebooks` aplicaba `scripts/strip-code.lua`, que
sustituía lo que hubiera entre centinelas `#---` por un `# TODO: completar en clase`; ahora
aplica `scripts/strip-delims.lua`, que solo borra las líneas `#---` y deja el código.

Los centinelas siguen en las fuentes y `check-centinelas.py` sigue comprobando que están
emparejados, pero su significado ha cambiado: ya no marcan un hueco, marcan **el trozo que
se escribe en directo al explicar**. Con eso, el presupuesto de huecos por sesión que había
aquí deja de tener sentido y se retira.

Lo que sí sigue vigente es qué bloques se explican, y eso se marca en el propio capítulo con
`.codigo-clave`. El criterio está en `estilo-codigo.md`.

**No decir en ningún sitio que el cuaderno tiene huecos.** Se corrigió en `curso/colab.qmd`
y en la primera página del capítulo 1.

## Cuadernos

**No se escriben a mano.** Salen del mismo `.qmd` del capítulo con `make notebooks`, que
llama a `scripts/crear-ipynb.py`. Consecuencias al escribir el capítulo:

- Lo que hay entre un par de `#---` **se conserva**; solo desaparecen las dos líneas
  centinela. Marcan el trozo que se escribe en directo al explicar, no un hueco.
- El preámbulo `.content-hidden` **no llega**, así que el primer bloque visible lleva los
  imports reales y la semilla.
- **Los macros del contrato de notación no hacen falta en el cuaderno: Pandoc los expande**
  al escribir el `ipynb`, los 100, incluidos los nueve `\DeclareMathOperator`. Medido sobre
  los cinco capítulos escritos: cero macros sin expandir, y las 1065 expresiones
  matemáticas de sus cuadernos válidas bajo MathJax, que es el motor de Colab.
  `scripts/crear-ipynb.py` lo comprueba en cada generación y falla si aparece alguno.
- Aun así, cada cuaderno lleva como **primera celda** la notación del curso, generada por
  `scripts/macros-mathjax.py`. No es para el cuaderno, es para las celdas nuevas que se
  teclean **en clase**: sin ella, `$\Riskproc{n}$` escrito en Colab no renderiza. Va en un solo
  `$...$` de una línea, que MathJax procesa y no dibuja (medido: cero glifos).
- Ese script traduce dos cosas que MathJax no acepta: `\DeclareMathOperator` pasa a
  `\newcommand` con `\operatorname`, y **`\coloneqq` pasa a `\mathrel{:=}`**. El segundo
  falla incluso en la configuración por defecto de MathJax 3, porque vive en la extensión
  `mathtools`, que Colab no carga. Es decir: **pegar `_macros.tex` tal cual en Colab no
  funciona**, y por eso existe el traductor.
- Al buscar macros sin expandir, la regex es `\\([A-Za-z]+)` y **no** `\\(\w+)`: el
  subrayado es carácter de palabra, así que `\w+` lee `\argmin_w` como `argmin_w` y el
  macro escapa a la comprobación.
- **El enlace a Colab se activa por documento**, desde agosto de 2026. Dos pasos: declarar
  `cuaderno: <nombre>.ipynb` en la cabecera YAML del `.qmd` y poner `{{< include
  ../assets/includes/_colab-link.qmd >}}` donde deba salir el enlace. El include construye
  la URL con `{{< meta cuaderno >}}` sobre el repositorio público, y se oculta en formato
  `ipynb` para que el cuaderno no se enlace a sí mismo. Lo tienen el capítulo 1 y
  `curso/colab.qmd`; los demás capítulos lo ganan cuando se publiquen. **No usar
  `QUARTO_DOCUMENT_FILE`**: Quarto no lo define al renderizar, comprobado.
- Los divs de referencia cruzada se desanidan con `restore-cells.lua`, de modo que el código
  dentro de `::: {#fig-...}` sí sale como celda ejecutable.
- El cuaderno se genera con `--no-execute`, así que un error de ejecución no se detecta ahí.
  Se detecta en `make sitio`.

`curso/colab.qmd` es la excepción a la regla anterior: es un anexo, no
un capítulo, y genera cuaderno porque es donde se aprende a usar la herramienta. Está
declarado a mano en `_quarto-notebooks.yml` y en `scripts/crear-ipynb.py`, que por defecto
solo recorre `capitulos/*.qmd`. Se ejecuta entero, como todos desde agosto de 2026.

Después de tocar un capítulo, `make notebooks` y comprobar que el `.ipynb` tiene los
`# TODO: completar en clase` donde tocan y que se ejecuta de arriba abajo en un entorno
limpio.
