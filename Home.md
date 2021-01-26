Welcome to the springBoot wiki!

Instalar desde la terminal
Ejemplo gradle. 

1.Download binary  
Bajar binario 

2. Unzip the distribution zip file in the directory of your choosing, e.g.:
Descomprimir desde la terminal con unzip

	**unzip gradle-6.8.1-bin.zip**

3. Configure your PATH environment variable to include the bin directory of the unzipped distribution
Agregar las variables al archivo .zshrc

	**export GRADLE_HOME=/ruta/gradle-6.8-2.1**

        **export PATH=$PATH:$JAVA_HOME/bin:$M2_HOME/bin:$GRADLE_HOME/bin**

4. Refresh .zshrc 

Cargar el archivo .zshrc en la terminal 

	**source $HOME/.zshrc**

5.Check your installation
Validar la instalación

	**grade -v**
