Recomendaciones
A menos que tu programa sea solo una prueba, siempre debes estructurar tu aplicación en clases que hereden de customtkinter.CTk para la ventana principal y customtkinter.CTkToplevel o customtkinter.CTkFrame para las ventanas o marcos secundarios. De esta manera, tendrás un código claro y legible y una aplicación escalable.

⚠️⚠️⚠️ Escribir mucho código de interfaz de usuario sin clases y en un solo archivo .py con variables globales como a menudo se hace es difícil de leer y muy mal estilo de programación.

La segunda recomendación es nunca usar el gestor de geometría .place(), sino usar .pack() para aplicaciones muy pequeñas o .grid() en cualquier otro caso. El problema con .place() es que parece simple al principio, cuando solo colocas unos pocos widgets en una ventana. Pero te bloqueas a ti mismo de ampliar tu aplicación. Si quieres insertar un widget en la parte superior, debes corregir las posiciones de todos los demás widgets debajo. Con grid o pack, todos los widgets se mueven y alinean automáticamente con un relleno y un tamaño mínimo / máximo dados. Al usar place nunca obtendrás un relleno consistente y una ventana receptiva.
Ejemplo mínimo de aplicación en un solo archivo con .pack()
import customtkinter
class App(customtkinter.CTk):
    def __init__(self):
        super().__init__()
        self.title("minimal example app")
        self.minsize(400, 300)
        self.button = customtkinter.CTkButton(master=self, command=self.button_callback)
        self.button.pack(padx=20, pady=20)
    def button_callback(self):
        print("button pressed")
if __name__ == "__main__":
    app = App()
    app.mainloop()
![image](https://user-images.githubusercontent.com/55922945/233783561-f93ee100-08dd-4398-a0d6-88bfe98dd977.png)
