# Estudio de viabilidad

En este documento analizo si el proyecto se puede hacer con los conocimientos, el dinero y el tiempo que tengo.

## 1. Viabilidad técnica

El proyecto se hace solo con HTML, CSS, JavaScript y Python, que son lenguajes que conozco. HTML, CSS y JavaScript los usaré para la parte visual y los juegos en el navegador, y Python para el servidor, la base de datos y la lógica de los juegos. Lo que más me va a costar son las animaciones de los juegos y conectar el JavaScript con Python, así que lo probaré al principio.

**Recursos que necesito:**
- Mi portátil (ya lo tengo)
- Visual Studio Code, Python y Git (gratis)
- Un navegador para probar la web (Chrome y Firefox) y mi móvil
- GitHub para el repositorio y para organizar las tareas
- Imágenes y sonidos libres de páginas como Kenney.nl

**Conclusión:** es viable.

## 2. Viabilidad económica

Todo lo que uso es gratis. Lo único que costaría dinero es el servidor y el dominio.

| Concepto | Coste |
|---|---|
| Portátil | Ya lo tengo |
| Programas | 0 € |
| Servidor (unos 5 €/mes durante 6 meses) | 30 € |
| Dominio | 10 € |
| **Total** | **40 €** (o 0 € con un hosting gratuito) |

Si fuera un proyecto real, calculo unas 300 horas de trabajo. A unos 20 €/h, serían unos 6.000 €.

**Conclusión:** es viable porque apenas tiene coste.

## 3. Viabilidad legal

- **Ley del juego (Ley 13/2011):** solo afecta al juego con dinero real. En mi proyecto las fichas no se compran ni se canjean, así que no necesito licencia.
- **Protección de datos (RGPD):** como guardo datos de usuarios, pondré una política de privacidad, pediré solo lo necesario, cifraré las contraseñas y el usuario podrá borrar su cuenta.
- **Cookies y aviso legal:** pondré el aviso legal y el aviso de cookies.
- **Menores:** en el registro el usuario tendrá que confirmar que es mayor de 18 años.

**Conclusión:** es viable mientras no se use dinero real.

## 4. Planificación

Empiezo en diciembre y la idea es terminar a finales de mayo, para la presentación en junio.

| Actividad | Depende de | Duración | Recursos |
|---|---|---|---|
| Análisis previo (estos documentos) | - | 1 semana | GitHub |
| Requisitos y casos de uso | Análisis | 1 semana | draw.io |
| Diseño de la base de datos | Requisitos | 1 semana | draw.io |
| Bocetos de las pantallas | Requisitos | 1 semana | Papel o draw.io |
| Maquetar las páginas en HTML y CSS | Bocetos | 1,5 semanas | VS Code, navegador |
| Preparar el servidor en Python | Diseño de la BD | 1 semana | Python, GitHub |
| Login y usuarios | Servidor | 1,5 semanas | Python, JavaScript |
| Saldo de fichas | Login | 1,5 semanas | Python |
| Ruleta | Saldo y maquetación | 2 semanas | Imágenes libres |
| Tragaperras | Saldo y maquetación | 1,5 semanas | Imágenes y sonidos libres |
| Blackjack | Saldo y maquetación | 2,5 semanas | Imágenes de cartas libres |
| Ranking, historial y panel de admin | Saldo | 2 semanas | - |
| Pruebas | Juegos | 2 semanas | Compañeros que lo prueben, móvil |
| Despliegue | Pruebas | 1 semana | Servidor, dominio |
| Memoria y presentación | Despliegue | 2 semanas | - |

El orden importa porque no puedo hacer los juegos sin tener antes el login, el saldo y las páginas maquetadas, ni hacer las pruebas sin tener los juegos terminados.

Si voy con retraso, lo primero que quitaría sería la tragaperras y el bono diario. Lo importante es tener el login, el saldo, la ruleta y el blackjack funcionando.

**Conclusión:** es viable, aunque con el tiempo algo justo.

## 5. Conclusión final

El proyecto se puede hacer. Técnicamente lo veo posible con HTML, CSS, JavaScript y Python, casi no cuesta dinero y legalmente no hay problema porque no se juega con dinero real. Lo único que tengo que vigilar es el tiempo, por eso tengo pensado qué partes quitaría si hace falta.
