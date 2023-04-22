# Windows PyInstaller (Auto Py to Exe)
Cuando se crea un archivo .exe en Windows con pyinstaller, hay dos cosas que se deben considerar. En primer lugar, no se puede utilizar la opción --onefile de pyinstaller, ya que la biblioteca customtkinter incluye no solo archivos .py, sino también archivos de datos como .json y .otf. PyInstaller no puede empaquetarlos en un único archivo .exe, por lo que se debe utilizar la opción --onedir.

En segundo lugar, se debe incluir el directorio customtkinter manualmente con la opción --add-data de pyinstaller. Por alguna razón, pyinstaller no incluye automáticamente los archivos de datos como .json de la biblioteca. Puede encontrar la ubicación de instalación de la biblioteca customtkinter con el siguiente comando:
pip show customtkinter
Se mostrará una ubicación, por ejemplo: c:\users\<nombre_de_usuario>\appdata\local\programs\python\python310\lib\site-packages

Luego agregue la carpeta de la biblioteca de la siguiente manera: --add-data 

"C:/Users/<nombre_de_usuario>/AppData/Local/Programs/Python/Python310/Lib/site-packages/customtkinter;customtkinter/"

Con Auto Py to Exe, se haría de la siguiente manera:
![image](https://user-images.githubusercontent.com/55922945/233783424-316d0131-9d83-495a-877c-92fd3384fa63.png)
