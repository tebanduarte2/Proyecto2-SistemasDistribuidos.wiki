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
## VM de la app

<img width="1648" height="754" alt="image" src="https://github.com/user-attachments/assets/2ebca581-77fb-49c5-83d8-7214692589f2" />

## Grupo de seguridad 

<img width="1419" height="509" alt="image" src="https://github.com/user-attachments/assets/8a07ca54-42a9-43c5-8f17-dba671f754c2" />

## VM de la DB

<img width="1654" height="765" alt="image" src="https://github.com/user-attachments/assets/92b47e14-355b-4b91-8c29-7b6253e2982e" />

## Grupo de seguridad

<img width="1364" height="407" alt="image" src="https://github.com/user-attachments/assets/79da7e36-623a-424d-a0d1-93c7695cb1e7" />

## Container ejecutandose en la en VM de la app

<img width="1487" height="73" alt="image" src="https://github.com/user-attachments/assets/7776b69e-068f-496a-9d93-59837d4dd7ed" />

## Container ejecutandose en la VM de la DB 

<img width="1384" height="75" alt="image" src="https://github.com/user-attachments/assets/69a30fdb-9151-4c68-98d5-29182aa093d5" />


