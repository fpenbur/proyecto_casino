# Casino online

Proyecto final de DAW - Curso 2026/2027
Autor: fpenbur

## Descripción

Mi proyecto es una web de casino donde los usuarios se registran y juegan con fichas virtuales. Al registrarte te dan unas fichas iniciales para jugar a la ruleta, al blackjack y a la tragaperras. También hay un ranking con los jugadores que más fichas tienen y un historial de partidas.

Las fichas **no se compran ni se pueden cambiar por dinero**, así que no es un casino de apuestas reales. Es solo para entretenimiento.

## Objetivos

- Hacer una aplicación web completa con frontend, backend y base de datos.
- Programar al menos 3 juegos de casino que funcionen bien.
- Que el saldo de fichas de cada usuario se guarde correctamente.
- Tener un panel de administración para gestionar usuarios.
- Subir la web a un servidor para que se pueda usar desde internet.

## Funcionalidades

- Registro e inicio de sesión
- Perfil de usuario
- Ruleta, blackjack y tragaperras
- Saldo de fichas y bono diario
- Historial de partidas y ranking
- Panel de administrador

## Tecnologías

- **HTML:** estructura de las páginas.
- **CSS:** diseño de la web y animaciones de los juegos (girar la ruleta, repartir cartas, rodillos de la tragaperras).
- **JavaScript:** la parte interactiva de la página. Recoge las apuestas, se comunica con el servidor sin recargar y muestra los resultados.
- **Python:** el backend. Se encarga del login, guarda los usuarios y las fichas en la base de datos y calcula el resultado de cada partida.

He elegido estas tecnologías porque son las que mejor manejo y son suficientes para este proyecto. Los resultados de los juegos se calculan en Python, en el servidor, y no en el JavaScript del navegador, para que nadie pueda hacer trampas modificando el código de la página.

## Fases del proyecto

1. **Análisis:** idea, viabilidad y riesgos (estos documentos).
2. **Requisitos:** qué tiene que hacer la aplicación y casos de uso.
3. **Diseño:** base de datos y bocetos de las pantallas.
4. **Desarrollo:** primero el login y los usuarios, después el saldo y luego los juegos.
5. **Pruebas:** comprobar que todo funciona y corregir errores.
6. **Despliegue:** subir la web a un servidor.
7. **Documentación:** memoria final y presentación.

## Documentos

- [Análisis de riesgos](./ANALISIS_RIESGOS.md)
- [Estudio de viabilidad](./ESTUDIO_VIABILIDAD.md)
