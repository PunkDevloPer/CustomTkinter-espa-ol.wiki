Los widgets que pertenecen juntos o crean una funcionalidad específica juntos deben colocarse en un marco, para que puedan separarse en el código y formen visiblemente una unidad en la interfaz de usuario.

Se debe crear un marco como una clase separada, que también se puede colocar en un archivo o módulo separado. Luego puede simplemente crear una instancia del marco en su clase de aplicación principal y colocarlo en la ventana. Otra gran ventaja es que puede mover fácilmente el marco dentro de la ventana de la aplicación, ya que no necesita cambiar las posiciones de todos los widgets dentro del marco.

A continuación, creé un cuadro que implementa un grupo de botones de radio con una etiqueta como encabezado. La clase hereda de CTkFrame y se extenderá por los métodos llamados get_value y set_value para obtener y configurar la cadena de botón de radio seleccionada actual:
class RadioButtonFrame(customtkinter.CTkFrame):
    def __init__(self, *args, header_name="RadioButtonFrame", **kwargs):
        super().__init__(*args, **kwargs)
        
        self.header_name = header_name

        self.header = customtkinter.CTkLabel(self, text=self.header_name)
        self.header.grid(row=0, column=0, padx=10, pady=10)

        self.radio_button_var = customtkinter.StringVar(value="")

        self.radio_button_1 = customtkinter.CTkRadioButton(self, text="Option 1", value="Option 1", variable=self.radio_button_var)
        self.radio_button_1.grid(row=1, column=0, padx=10, pady=10)
        self.radio_button_2 = customtkinter.CTkRadioButton(self, text="Option 2", value="Option 2", variable=self.radio_button_var)
        self.radio_button_2.grid(row=2, column=0, padx=10, pady=10)
        self.radio_button_3 = customtkinter.CTkRadioButton(self, text="Option 3", value="Option 3", variable=self.radio_button_var)
        self.radio_button_3.grid(row=3, column=0, padx=10, pady=(10, 20))

    def get_value(self):
        """ returns selected value as a string, returns an empty string if nothing selected """
        return self.radio_button_var.get()

    def set_value(self, selection):
        """ selects the corresponding radio button, selects nothing if no corresponding radio button """
        self.radio_button_var.set(selection)
Este cuadro ahora se puede colocar en la ventana de la aplicación creando una instancia, como lo haría para un estándar CTkFrame:
import customtkinter


class App(customtkinter.CTk):
    def __init__(self):
        super().__init__()

        self.geometry("500x300")
        self.title("RadioButtonFrame test")

        self.radio_button_frame_1 = RadioButtonFrame(self, header_name="RadioButtonFrame 1")
        self.radio_button_frame_1.grid(row=0, column=0, padx=20, pady=20)

        self.frame_1_button = customtkinter.CTkButton(self, text="Print value of frame 1", command=self.print_value_frame_1)
        self.frame_1_button.grid(row=1, column=0, padx=20, pady=10)

    def print_value_frame_1(self):
        print(f"Frame 1 value: {self.radio_button_frame_1.get_value()}")


if __name__ == "__main__":
    app = App()
    app.mainloop()