# Inicializar base de datos
## 1. Realizar backup de la base de datos.
## 2. Eliminar la base de datos.
## 3. Crear la base de datos con nombre complementaria.
## 4. Ejecutar el siguiente comando en el directorio del aplicativo.
    cd /apps/html/complementaria
    php app/console doctrine:scheme:create
