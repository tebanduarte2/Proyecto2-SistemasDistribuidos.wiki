# Pagina desplegada en VM con dominio y SSH

<img width="1859" height="860" alt="image" src="https://github.com/user-attachments/assets/dc9f1d6e-a37b-4cad-9440-6ddf3f1c13f0" />


# Implementación 
## Docker compose de la VM de la App
```yaml


version: '3.8'

services:
  flaskapp:
    build: .
    restart: always
    environment:
      # Configuración de MySQL (VM1)
      - DB_HOST=172.31.31.35  # IP PRIVADA real de VM1
      - DB_PORT=3306
      - DB_NAME=bookstore_db
      - DB_USER=bookstore_user
      - DB_PASSWORD=admin
    ports:
      - "5000:5000" 


```
## Docker compose de la VM de MYSQL
```yaml


version: '3.1'
services:
  db:
    image: mysql:5.7
    container_name: bookstore-mysql
    restart: always
    ports:
      - "3306:3306"  # Expuesto para que VM1 pueda conectarse
    environment:
      MYSQL_DATABASE: bookstore_db
      MYSQL_USER: bookstore_user
      MYSQL_PASSWORD: admin  # Usa una contraseña más segura
      MYSQL_ROOT_PASSWORD: admin123qwe  # Mejor definir root password explícitamente
    volumes:
      - db_data:/var/lib/mysql
    networks:
      - bookstore_network

volumes:
  db_data:

networks:
  bookstore_network:
    driver: bridge


```