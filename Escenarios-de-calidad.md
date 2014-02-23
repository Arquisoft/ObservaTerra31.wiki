## Definición

Un escenario de calidad es un **requisito** específico de un **atributo de calidad** que están compuestos por:

1. **Fuente de estímulo:** Esta es alguna entidad (un ser humano, un sistema de ordenador, o cualquier otro actuador) que generó el estímulo.
1. **Estímulo:** El estímulo es una condición que debe ser considerada cuando llega a un sistema.
1. **Artefacto:** Es el elemento que está estimulado o afectado por el estímulo. Éste puede ser todo el sistema o algunas partes del mismo.
1. **Entorno:** El estímulo se produce en ciertas condiciones. El sistema puede estar en una condición de sobrecarga, puede estar en ejecución, etc. cuando el estímulo se produce. También puede ocurrir que haya otras condiciones que puedan ser ciertas y que formen parte del entorno.
1. **Respuesta:** La respuesta es la actividad que se realiza después de la llegada del estímulo.
1. **Medición de la respuesta:** Cuando la respuesta se produce, ésta debe ser medible de alguna manera para que el requisito pueda ser probado y validado.

## Lista de escenarios

| Número | Fuente de estímulo | Estímulo | Artefacto | Entorno | Respuesta | Medición de respuesta | Atributos |
| :----: |:-----------------: | :------: | :-------: | :-----: | :-------: | :--------------------: | :------: |
| 1 | Usuario no privilegiado (registrado/anónimo)  | Consulta (petición web) | Buscador, base de datos pública | En ejecución | Información verificada, de existir, sobre los palabras de búsqueda | Respuesta en menos de 10 segundos y resultados internacionalizados de valores agrupados | Internacionalización, Rendimiento, Usabilidad y Seguridad |
| 2 | Usuario privilegiado | Consulta (petición web) | Buscador, base de datos privada | En ejecución | Informes originales, de existir, sobre los palabras de búsqueda | Respuesta en menos de 10 segundos. | Rendimiento |
| 3 | Usuario registrado | Transferencia de archivos (subida) | Base de datos privada | En ejecución | Visualización del progreso de subida y confirmación | Informes en menos de 3 minutos, contenido audiovisual en menos de 40 minutos | Rendimiento |
| 4 | Desarrollador | Añadir nueva fuente | Sistema de recolección | En ejecución | No es necesaria la recompilación | Instantáneo | Modificabilidad |
