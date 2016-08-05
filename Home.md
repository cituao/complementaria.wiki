# Manual para la instalación del aplicativo web actividades complementarias!

### 1. Para instalar el aplicativo clonarlo en el web root del servidor web.
    cd /apps/html
    git clone https://github.com/cituao/complementaria complementaria

### 2. Agregar en el archivo parameters.yml al final session_max_idle_time:900

### 3. Ejecutar el composer dentro del directorio complementaria debe especificar los parámetros de base de datos tales como: host, puerto y nombre.
 
    cd /apps/html/complementaria
    /usr/local/bin/composer install
    
### 4. Crear cache y recursos.
     php app/console cache:clear
     php app/console assetic:dump --env=prod --no-debug

### 5. Asignar permisología.
    chmod -R 777 app/cache app/logs

### 6. Crear base de datos con el nombre de complementaria y crear usuario con nombre symfony. Luego crear el esquema de base de datos con el siguiente comando.
    php app/console doctrine:schema:create

