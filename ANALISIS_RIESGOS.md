# Análisis de riesgos

En este documento pongo los problemas que pueden surgir durante el proyecto y lo que voy a hacer para evitarlos o solucionarlos.

Valoro cada riesgo según su probabilidad (si es fácil que pase) y su impacto (cuánto afectaría al proyecto), en tres niveles: **bajo, medio y alto**.

## Tabla de riesgos

| Riesgo | Probabilidad | Impacto | Qué haré para evitarlo | Qué haré si pasa |
|---|---|---|---|---|
| No me da tiempo a terminarlo todo | Alta | Alto | Hacer una planificación con algo de margen y empezar por lo más importante | Quitar algún juego o funcionalidad secundaria |
| Querer añadir demasiadas cosas | Media | Alto | Dejar claro desde el principio lo que voy a hacer | Apuntar las ideas nuevas como mejoras futuras |
| Coincide con exámenes o prácticas | Alta | Medio | Adelantar trabajo en vacaciones | Reorganizar las tareas y avisar al tutor |
| Problemas para conectar el JavaScript con el backend en Python | Media | Medio | Hacer una prueba sencilla de conexión al principio | Buscar en la documentación o preguntar al tutor |
| Animaciones de los juegos difíciles de hacer con CSS y JavaScript | Media | Medio | Empezar con animaciones sencillas | Dejar animaciones más simples |
| Errores en la lógica de los juegos (pagos de la ruleta, reglas del blackjack) | Media | Alto | Probar cada juego con muchos casos distintos | Desactivar el juego hasta arreglarlo |
| Que el saldo de fichas se guarde mal | Media | Alto | Comprobar siempre el saldo en el servidor antes de cada apuesta y guardar un historial de movimientos | Recalcular el saldo con el historial |
| Que un usuario haga trampas desde el navegador | Alta | Alto | Calcular todos los resultados en Python, nunca en el JavaScript | Bloquear la cuenta y devolver el saldo a como estaba |
| Fallos de seguridad (inyección SQL, XSS, contraseñas) | Media | Alto | Usar consultas parametrizadas, validar los datos y cifrar las contraseñas | Arreglar el fallo lo antes posible |
| Subir contraseñas o claves a GitHub | Media | Alto | Guardar las claves en un archivo aparte incluido en el `.gitignore` | Cambiar todas las claves |
| Perder el código | Baja | Alto | Hacer push a GitHub todos los días | Clonar el repositorio otra vez |
| Que el servidor falle el día de la presentación | Baja | Alto | Probar el despliegue con tiempo | Llevar el proyecto preparado para ejecutarlo en local |
| Protección de datos (RGPD) | Media | Medio | Pedir solo los datos necesarios y poner una política de privacidad | Corregir la política y borrar los datos que no hagan falta |

## Riesgos más importantes

Los riesgos que más me preocupan son **no llegar a tiempo** y **que la gente haga trampas** en los juegos. Para el primero voy a priorizar lo importante (login, saldo, ruleta y blackjack) y dejar el resto para el final. Para el segundo, el JavaScript solo enviará la apuesta y mostrará el resultado: todo se calcula en Python, así que aunque alguien toque el código de la página no podrá cambiar el resultado.

Revisaré esta tabla al acabar cada fase por si aparecen riesgos nuevos.
