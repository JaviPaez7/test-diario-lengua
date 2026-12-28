# Test diario de lengua

Examen diario de ortografía y gramática con el formato del ingreso en la Guardia Civil, pensado para el móvil. Sin cuentas, sin servidor y sin IA.

**Web:** https://lengua.javistudio.dev

## Qué hace

- **Examen de hoy:** 5 frases con 4 palabras subrayadas y 20 frases de gramática. Se marca lo que está mal; con 6 errores en una de las dos partes, no apto.
- **Repaso rápido:** más de 3.000 preguntas de elegir la opción buena, con la regla al corregir.
- **Fallos:** lo que se falla vuelve a salir hasta acertarlo dos veces seguidas.
- **Semana:** aciertos por tema y qué repasar.
- **Aviso:** recordatorio diario para el calendario.

El formato sale de las [bases de 2026](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-9982). Las preguntas son de práctica: no son oficiales ni tienen relación con la Guardia Civil.

## Cómo funciona

Todo está en `index.html`, sin compilación ni dependencias. Los datos de cada persona se guardan en su navegador (`localStorage`) y no se envían a ningún sitio.

Para verla en local:

```sh
python -m http.server
```

## Añadir preguntas

Las preguntas están al principio del script de `index.html`:

- **Palabras** (`PALABRAS`): `correcta|errónea|errónea;explicación`, una por línea en su tema. La primera es la buena.
- **Frases** (`FRASES`): `[tema, "frase con ___", "correcta|errónea", "explicación"]`.
- **Frases de examen** (`FRASES_EXAMEN`): `El {conserje|conserge} {advirtió|adbirtió}…`, con 4 palabras por frase. Las nuevas van al final, porque su posición sirve para no repetirlas.

Cambiar el texto de una pregunta borra su historial de aciertos y fallos.

Si ves una respuesta mal, abre una incidencia.

## Licencia

[MIT](LICENSE).
