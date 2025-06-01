# Instalación de MongoDB Community Edition en Ubuntu (Linux)

## Requisitos

* Ubuntu 20.04 o superior (también funciona en 22.04)

* Acceso como superusuario (sudo)

## Paso 1:

### Importar la clave GPG pública

![image](https://github.com/user-attachments/assets/d7352590-c0c2-4a34-8e4b-11bb82f48124)

## Paso 2:

### Crear el archivo de lista del repositorio

echo "deb [ signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu $(lsb_release -cs)/mongodb-org/8.0 multiverse" | \
  sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list

## Paso 3:

### Actualizar e instalar MongoDB

![image](https://github.com/user-attachments/assets/ac619e30-51d6-4be3-bae5-4041a1b19970)

## Paso 4:

### Iniciar y habilitar el servicio

![image](https://github.com/user-attachments/assets/f5f70dab-aa53-4220-8dfa-fe182d5cfb78)

## Paso 5:

### Verificar estado del servicio

![image](https://github.com/user-attachments/assets/7ceff1e1-17c7-4c8d-b177-15d7184ad92b)

## Paso 6:

### Probar MongoDB

![image](https://github.com/user-attachments/assets/23ce9b35-a2b2-4d3f-8dde-677ffa534709)
