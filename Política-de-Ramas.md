El proyecto se organizará de la siguiente manera:

* **Rama principal (main):** Contiene una versión estable del proyecto. No se permiten commits directos; todas las contribuciones deben pasar por revisión.

* **Rama de desarrollo (develop):** Integra nuevas funcionalidades antes de fusionarlas en main mediante un pull request. Sirve para pruebas e integración de contribuciones.

* **Resto de ramas:** estas se crearán a partir de la rama develop y deberán estar escritas en minúsculas y seguir la estructura ‘tipo/issueId-título’ donde:
   * **tipo** será el tipo de la _Issue_ escrito en minúsuclas.
   * **issueId** será el número de la _Issue_ a la que hace referencia.
   * **título** será un pequeños texto en inglés de no más de 5 palabras separadas por guiones _"-"_ que resuma el nombre de la _Issue_.

<hr>

* **Eliminación de ramas:** Las ramas vinculadas a _Issues_ se eliminan tras fusionarse con _develop_ sólo si su _Issue_ se cierra, manteniendo así el repositorio limpio.

* **Arreglos rápidos:** Si se detecta un fallo fácil y rápido de solucionar, se podrá hacer desde una rama llamada _hotfix_. Esta deberá ser eliminada tras fusionarse con _develop_.