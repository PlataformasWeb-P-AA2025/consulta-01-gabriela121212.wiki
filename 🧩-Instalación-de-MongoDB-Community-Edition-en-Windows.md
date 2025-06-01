# Instalación de MongoDB Community Edition en Windows

## Paso 1:

### Descargar el instalador

Ir a la pagina oficial

https://www.mongodb.com/try/download/community

Elige:

* Version: 8.0.0 o la más reciente

* OS: Windows

* Package: MSI

![image](https://github.com/user-attachments/assets/6d6f4ad3-e2c7-4bb6-9c9d-40ae797aa268)

## paso 2:

### Ejecutar el instalador (.msi)

* Haz doble clic en el archivo .msi descargado.

* Selecciona Complete cuando se te pregunte por el tipo de instalación.

* Marca la opción Install MongoDB as a Service (para que se inicie automáticamente).

* Deja activado MongoDB Compass si deseas una interfaz gráfica.

## paso 3:

### Configurar las variables de entorno (PATH)

Abre el Explorador de Archivos y ve a la ruta:

Copia esta ruta.

![image](https://github.com/user-attachments/assets/06326a7d-d53c-4c84-a86b-b30950c02c58)

Luego:

* Click derecho en Este equipo > Propiedades

* Ir a Configuración avanzada del sistema

* Clic en Variables de entorno

* En “Variables del sistema”, selecciona Path > Editar

* Agregar nueva entrada con la ruta del binario

* Aceptar y cerrar todo

## Paso 4:

### Verificar instalación

Abre el Símbolo del sistema (CMD) y ejecuta:

![image](https://github.com/user-attachments/assets/c5af4073-1325-49de-aa51-20196298acd4)

## Paso 5:

### Probar MongoDB

Abre una nueva terminal y ejecuta:

![image](https://github.com/user-attachments/assets/80534281-4278-4517-98cb-5b1559ac4ad0)
