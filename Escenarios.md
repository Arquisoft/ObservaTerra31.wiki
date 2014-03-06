###Escenarios calidad
Escenario Nº  | Fuente de estímulo | Estímulo | Artefacto | Entorno | Respuesta |Medición de la respuesta|Atributo de calidad  asociado |
|:---: | :----: |:-----------------: | :------: | :-------: | :-----: | :-------: | :--------------------: | :----:|
| 1 | Usuario | Consulta |Servidor web| Ejecución | Mostrar contenido. El servidor debe funcionar 24x7 |Instantaneo | AT001 |
| 2 | _"No hay internet"_  | Caída de la red | Administrador de sistemas | En ejecución | El programa detecta la desconexión e intenta reconectarse proactivamente | Inestimable | AT001 |
| 3 |Caida servidor| Denegacion Servicio | Servidor web | Ejecución | Mensaje error e intento de restablecer el servicio | Inestimable | AT001 |
| 4 | Sistema en desarrollo | Desarrollo | Hardware y equipo desarrollo bajo | | | | AT002 |
| 5 | Usuario | Consulta (petición web) | Buscador, base de datos pública | En ejecución | Búsqueda de información filtrada por idiomas | < 7s | AT003 |
| 6 | Usuario registrado | Elaborar comparativa | Base de datos pública | En ejecución | El sistema facilita la difusión del contenido generado (TweetButton, Like, +1)  | < 6s | AT003 |
| 7 | Usuario | Visualización de datos estadísticos | Base de datos pública | En ejecución | Gráficos expresivos (diagramas de _tartas_) | < 3s | AT003 |
| 8 | Usuario | Visualización datos | Aplicación web | En ejecución | Idioma en función de la preferencia | Automático | AT004 |
| 9 | Usuarios  | Consulta (petición web) | Buscador, base de datos pública | En ejecución | Información verificada, de existir, sobre los palabras de búsqueda. Ha de preservar la privacidad. | < 10s | AT005 |
| 10 | Sistema  | Generación de backup automática | Bases de datos | En ejecución | Realización de una copia de seguridad | < 6 min | AT006 |
| 11 | Usuarios registrados  | Subida de archivos | Verificador | En ejecución | Verificación de que el archivo no es dañino y esta bien formado | < 4 min | AT006 |
| 12 | Usuarios  | Intento de login | Base de datos y web | En ejecución | Entra en sesión si los credenciales son correctos, sino error. | < 10s | AT007 |
| 13 | Desarrollador | Añadir nueva fuente | Sistema de recolección | En ejecución | No es necesaria la recompilación | Instantáneo | AT008 |
| 14 | Usuario registrado | Elaborar comparativa | Base de datos pública | En ejecución | El contenido generado se puede reutilizar (embedded) | < 8s | AT008 |
| 15 |Fuentes de datos| aparicion nuevas fuentes de datos| Servidor Web | Ejecución | Aparicion de nuevas fuentes de datos de las que recabar información sin necesidad de recompilar |Inestimable actualmente | AT009 |
| 16 | Crecimiento del sistema | Aumento recursos del sistema | Servidor Web | Ejecución | Aumento servidores o aumento de la capacidad de los servidores existentes | Inestimable actualmente | AT010 |
| 17 | Usuario | Realizar consulta | Buscador | En ejecución | Documentos/archivos relevantes a la búsqueda | < 5 s| AT011 |
| 18 | Petición periódica | Recoger datos de una ONG | Recolector de datos  | En ejecución | Se añaden los documentos y archivos recolectados a la base de datos | < 10s por archivo | AT012 |
| 19 | Usuario registrado | Crear comparativa | Base de datos pública | En ejecución | Se genera la comparativa (reutilizable a través de su URL)  | < 5s | AT012 |
| 20| Usuario | Inicio de sesión | Session manager | En ejecución | Se acepta o rechaza el intento de inicio de sesión  | < 5s | AT013 |

