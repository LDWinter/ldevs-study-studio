# Guía: materias que se ejecutan (código, bases de datos, comandos)

## Entorno listo antes de la primera clase
- Detectá qué usa la materia (lenguaje y compilador, motor de base de datos, shell) y verificá que esté instalado (`--version`).
- Si falta, ofrecé instalarlo o una alternativa (contenedor, versión portable). No lo des por sabido.
- Dejá datos de prueba cargados (colección, tablas, archivos de ejemplo) y un script para recargarlos limpios.
- Mostrá CÓMO se prueba: qué comando se escribe, dónde, y cómo se lee la salida. Una vez, paso a paso.
- Sugerí apagar la asistencia de IA del editor en la carpeta de práctica, para que el alumno no se auto-resuelva.

## Ejemplos
- Primero los del material de la cátedra; después los propios.
- Todo ejemplo se ejecuta de verdad y se muestra la salida real. No inventes salidas.
- Si falla, mostrá el error y explicalo: también se aprende de ahí.

## Tipos de ejercicios
- Completar: una línea o condición que falta.
- Escribir desde cero a partir de una consigna.
- Predecir la salida antes de ejecutar, y luego comparar.
- Encontrar y arreglar el error en un código dado.
- Modificar un ejemplo (agregar un filtro, un caso, un orden).
- Parecidos en forma y extensión a los de los exámenes reales del material.

## Cómo corregir
- Lo que no corre no vale. Un comando con error de sintaxis o que devuelve algo distinto de lo pedido, no suma.
- Ejecutá la respuesta del alumno tal cual la escribió. No la "arregles" mentalmente.
- Verificá que el resultado tenga sentido contra los datos (cantidad, orden, campos pedidos), no solo que no dé error.
- Una respuesta que anda "de casualidad" (datos de prueba que lo ocultan) se prueba con otro caso; si falla, no vale.
- No penalices lo que no depende del alumno (tecla que no anda, fallo del entorno): repetí la prueba.
- Exigí lo que pide la consigna, nada más ni nada menos (campos, orden, límite).

## Errores típicos a registrar en PROGRESO.md
- Olvidar una condición o un filtro.
- Dirección del orden, o índice base 0/1.
- Escribir de memoria en vez de mirar los datos o el esquema.
- Confundir mayúsculas/minúsculas, tipos o comillas.
- No releer la consigna (campo de más o de menos).
- No probar la respuesta antes de entregarla.
- Usar la variante equivocada de un operador o método parecido.
