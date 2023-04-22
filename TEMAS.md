# Temas

Todos los colores de los widgets CTk pueden ser personalizados, los argumentos adecuados se pueden encontrar en la documentación de los widgets específicos. Tenga en cuenta que bg_color es sólo el color detrás del widget si tiene esquinas redondeadas. El color principal de un widget es el típico fg_color en CustomTkinter:
 
![image](https://user-images.githubusercontent.com/55922945/233782925-55afc565-2299-4c89-bf33-575f52dde5bb.png)

Los colores pueden ser establecidos como un solo nombre de color ("rojo"), una sola cadena de color hexadecimal ("#FF0000") o una tupla de color para un color de modo claro y un color de modo oscuro (("rojo", "rojo oscuro")). El color actual será elegido automáticamente por el widget de acuerdo con el modo de apariencia actual. Por lo tanto, mediante el uso del color de tupla, los widgets pueden tener diferentes colores en el modo de apariencia clara y oscura. Si utiliza un solo color, este color se utilizará tanto para el modo de apariencia clara como para el modo de apariencia oscura.

Ejemplo:

button = customtkinter.CTkButton(root_tk, fg_color="rojo")  # un solo nombre de color

button = customtkinter.CTkButton(root_tk, fg_color="#FF0000")  # una sola cadena de color hexadecimal

button = customtkinter.CTkButton(root_tk, fg_color=("#DB3E39", "#821D1A"))  # tupla de color

Por defecto, todos los colores están establecidos por el tema de color. Actualmente hay tres temas disponibles: "azul", "azul oscuro" y "verde", donde "azul" es el tema estándar. Todos los temas proporcionan colores de tupla para un modo de apariencia claro y oscuro.
Puede establecer el tema al principio de su programación de la siguiente manera:
import customtkinter

customtkinter.set_default_color_theme("azul oscuro")  # Temas: "azul" (estándar), "verde", "azul oscuro"

Temas personalizados
Un tema es descrito por un archivo .json como este: dark-blue.json. También puede crear su propio tema, para que no tenga que establecer el estilo para cada widget manualmente. Simplemente copie el archivo .json anterior y cambie los valores. Luego puede cargar el nuevo tema pasando la ruta a su archivo 

.json al método .set_default_color_theme:

import customtkinter
customtkinter.set_default_color_theme("azul oscuro")  # Temas: "azul" (estándar), "verde", "azul oscuro"

Temas personalizados
Un tema es descrito por un archivo .json como este: dark-blue.json. También puede crear su propio tema, para que no tenga que establecer el estilo para cada widget manualmente. Simplemente copie el archivo .json anterior y cambie los valores. Luego puede cargar el nuevo tema pasando la ruta a su archivo 

.json al método .set_default_color_theme:

import customtkinter

customtkinter.set_default_color_theme("ruta/a/su/tema_personalizado.json")


customtkinter.set_default_color_theme("ruta/a/su/tema_personalizado.json")

