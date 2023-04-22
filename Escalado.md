
## Soporte HighDPI
CustomTkinter soporta el escalado HighDPI en macOS y Windows de forma predeterminada. En macOS, el escalado funciona automáticamente para las ventanas Tk. En Windows, la aplicación se vuelve compatible con DPI (windll.shcore.SetProcessDpiAwareness (2)) y se detecta el factor de escalado actual de la pantalla. Luego, CustomTkinter escala cada elemento y las dimensiones de la ventana por este factor.
![image](https://user-images.githubusercontent.com/55922945/233783508-f182e8b6-f34a-4bfa-9940-764a7c6d819d.png)

Puede desactivar este escalado automático de la siguiente manera:
customtkinter.deactivate_automatic_dpi_awareness()

Entonces, la ventana se verá borrosa en Windows con un valor de escalado superior al 100%.
## Escalado personalizado

Además del factor de escalado detectado automáticamente, también puede establecer sus propios factores de escalado para la aplicación de la siguiente manera:
customtkinter.set_widget_scaling(float_value)  # dimensiones de widgets y tamaño de texto
customtkinter.set_window_scaling(float_value)  # dimensiones de geometría de la ventana
