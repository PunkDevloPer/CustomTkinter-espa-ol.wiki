## Modo de Apariencia
El modo de apariencia decide qué color se tomará de los colores de la tupla si el color se especifica como un color de tupla. Puedes establecer el modo de apariencia en cualquier momento con el siguiente comando:

import customtkinter
customtkinter.set_appearance_mode("system")  # valor predeterminado

customtkinter.set_appearance_mode("dark")    # modo oscuro

customtkinter.set_appearance_mode("light")   # modo claro

Si estableces el modo de apariencia en "system", se leerá el modo actual del sistema operativo. También se adaptará si el modo de apariencia del sistema operativo cambia durante la ejecución del programa. Ten en cuenta que en Linux siempre estará en el modo "light" si se establece en "system", ya que no se puede leer el modo del sistema operativo en este momento. Probablemente se implementará en el futuro.
