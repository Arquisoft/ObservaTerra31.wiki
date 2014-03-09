## Definición

Un escenario de calidad es un **requisito** específico de un **atributo de calidad** que están compuestos por:

1. **Fuente de estímulo:** Esta es alguna entidad (un ser humano, un sistema de ordenador, o cualquier otro actuador) que generó el estímulo.
1. **Estímulo:** El estímulo es una condición que debe ser considerada cuando llega a un sistema.
1. **Artefacto:** Es el elemento que está estimulado o afectado por el estímulo. Éste puede ser todo el sistema o algunas partes del mismo.
1. **Entorno:** El estímulo se produce en ciertas condiciones. El sistema puede estar en una condición de sobrecarga, puede estar en ejecución, etc. cuando el estímulo se produce. También puede ocurrir que haya otras condiciones que puedan ser ciertas y que formen parte del entorno.
1. **Respuesta:** La respuesta es la actividad que se realiza después de la llegada del estímulo.
1. **Medición de la respuesta:** Cuando la respuesta se produce, ésta debe ser medible de alguna manera para que el requisito pueda ser probado y validado.

## Lista de escenarios

### Accesibilidad/Usabilidad

| Fuente de estímulo | Estímulo | Artefacto | Entorno | Respuesta | Medición de respuesta |
| :----: |:-----------------: | :------: | :-------: | :-----: | :-------: | :--------------------: | 
| Usuario | Consulta (petición web) | Buscador, base de datos pública | En ejecución | Búsqueda de información en filtrada por idiomas | < 7s |
| Usuario registrado | Difundir información | Base de datos pública | En ejecución | El sistema facilita la difusión del contenido generado (TweetButton, Like, +1)  | < 6s |
| Usuario | Visualización de datos estadísticos | Base de datos pública | En ejecución | Gráficos expresivos (diagramas de _tartas_) | < 3s |

### Adaptabilidad

| Fuente de estímulo | Estímulo | Artefacto | Entorno | Respuesta | Medición de respuesta |
| :----: |:-----------------: | :------: | :-------: | :-----: | :-------: | :--------------------: |
| Desarrollador | Añadir nueva fuente | Sistema de recolección | En ejecución | No es necesaria la recompilación | Instantáneo |
| Usuario registrado | Elaborar comparativa | Base de datos pública | En ejecución | El contenido generado se puede reutilizar (embedded) | < 8s |

### Seguridad

| Fuente de estímulo | Estímulo | Artefacto | Entorno | Respuesta | Medición de respuesta |
| :----: |:-----------------: | :------: | :-------: | :-----: | :-------: | :--------------------: | 
| Usuarios  | Consulta (petición web) | Buscador, base de datos pública | En ejecución | Información verificada, de existir, sobre los palabras de búsqueda. Ha de preservar la privacidad. | < 10s | 
| Usuarios  | Intento de login | Base de datos y web | En ejecución | Entra en sesión si los credenciales son correctos, sino error. | < 10s | 
| _"No hay internet"_  | Caída de la red | Administrador de sistemas | En ejecución | El programa detecta la desconexión e intenta reconectarse proactivamente | Inestimable | 
| Sistema  | Generación de backup automática | Bases de datos | En ejecución | Realización de una copia de seguridad | < 6 min | 
| Usuarios registrados  | Subida de archivos | Verificador | En ejecución | Verificación de que el archivo no es dañino y esta bien formado | < 4 min | 

### Rendimiento

| Fuente de estímulo | Estímulo | Artefacto | Entorno | Respuesta | Medición de respuesta |
| :----: |:-----------------: | :------: | :-------: | :-----: | :-------: | :--------------------: |
| Usuario | Realizar consulta | Buscador | En ejecución | Documentos/archivos relevantes a la búsqueda | < 5 s|
| Petición periódica | Recoger datos de una ONG | Recolector de datos  | En ejecución | Se añaden los documentos y archivos recolectados a la base de datos | < 10s por archivo |
| Usuario registrado | Crear comparativa | Base de datos pública | En ejecución | Se genera la comparativa (reutilizable a través de su URL)  | < 5s |
| Usuario | Inicio de sesión | Session manager | En ejecución | Se acepta o rechaza el intento de inicio de sesión  | < 5s |

### Disponibilidad

| Fuente de estímulo | Estímulo | Artefacto | Entorno | Respuesta | Medición de respuesta |
| :----: |:-----------------: | :------: | :-------: | :-----: | :-------: | :--------------------: | 
|Usuario | Consulta | Servidor Web |Servidor web| Ejecución | Mostrar contenido. El servidor debe funcionar 24x7 |Instantaneo |
|Caida servidor| Denegacion Servicio | Servidor web | Ejecución | Mensaje error e intento de restablecer el servicio | Inestimable |


### Modificabilidad

| Fuente de estímulo | Estímulo | Artefacto | Entorno | Respuesta | Medición de respuesta |
| :----: |:-----------------: | :------: | :-------: | :-----: | :-------: | :--------------------: | 
|Fuentes de datos| aparicion nuevas fuentes de datos| Servidor Web | Ejecución | Aparicion de nuevas fuentes de datos de las que recabar información sin necesidad de recompilar |Inestimable actualmente |