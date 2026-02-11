Los mensajes de commit deberán seguir el formato [“Conventional Commits”](https://www.conventionalcommits.org/en/v1.0.0/) e incluir mensajes descriptivos y concisos, incluyendo información relevante sobre los cambios realizados. La estructura será ‘**TIPO**(**SCOPE**): **TAREA**’ donde:

* **TIPO** será una de las siguientes conforme a la naturaleza del commit:
   * **feat:** introduce una nueva funcionalidad al código.
   * **fix:** soluciona un bug o error en el código.
   * **docs:** cambios o adiciones en la documentación.
   * **test:** cambios o adiciones en tests.
   * **style:** cambios que sea exclusivamente de estilos y diseño.
   * **refactor:** destinado a la refactorización del código.


* **SCOPE** será el ámbito al que pertenece esa _Issue_.


* **TAREA** será una corta frase escrita en inglés y con las siguientes directrices:
   * Debe comenzar por un verbo en infinitivo en minúsculas.
   * No usar signos al final del mensaje.
   * El mensaje de _commit_ no deberá contener ningún mensaje de espacios en blanco.
   * Ser corto y conciso, para ello se establecen un máximo de 50 caracteres.
