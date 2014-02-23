
## Puntos tratados

* Especificación de requisitos iniciales.
* Identificación de [stakeholders](https://github.com/Arquisoft/ObservaTerra31/wiki/Stakeholder).
* Identificación de [atributos de calidad](https://github.com/Arquisoft/ObservaTerra31/wiki/Atributos-de-calidad).
* Elaboración de una lista de [escenarios de calidad](https://github.com/Arquisoft/ObservaTerra31/wiki/Escenarios-de-calidad).

## Visión global del sistema

### Características citadas del sistema

* **Recopilación automática de datos:** El sistema ha de suscribirse a unas fuentes de datos públicas. Esto implica varios formatos y varias frecuencias de publicación.
* **Internacionalizado:** El sistema es a nivel mundial. Es de vital importancia que la información sea lo más accesible.
* **Privacidad:** El sistema ha de preservar la privacidad de las personas que han sido objeto de estudio mediante diversas técnicas (ocultación de nombre, presentación de valores agregados, porcentajes...).
* **Visualización de datos:** El sistema ha de mostrar de manera expresiva muy diversos tipos de información.
* **Buscador:** El portal contará con un buscador propio.
* **Portal web.**

### Primer planteamiento

La reunión terminó por derivar en un primer acercamiento a la visión global del sistema. Por un lado, se identificaron módulos comentados anteriormente como el recolector de información automática, presentación e internacionalización o el validador de datos.

![Esbozo del sistema](http://i.imgur.com/qtEgqKi.png)

Una de las primeras propuestas fue la anterior, un sistema con dos bases de datos: una de ellas contiene la información original (accesible para usuarios privilegiados) y, la otra, información procesada (pública). Mediante un heurístico de agrupación los datos del repositorio privado, previamente validados, son transformados y guardados en la segunda base para su posterior representación.