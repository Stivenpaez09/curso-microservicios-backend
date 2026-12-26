Para iniciar el contenedor general que levanta kafka y Kafka UI se hace con el comando de:
docker compose up -d

Para inciar el cotnenedor de a carpeta auth o que ahi que hacer es aplicar los comandos para ingresar desde la terminal a la carpeta de auth y luego si evantar el servicios desde ahí:
cd .\auth
docker compose run --rm --build --no-deps backend_auth django-admin startproject core .
docker compose up -d --wait
docker compose exec backend_auth python manage.py migrate
docker compose ps
