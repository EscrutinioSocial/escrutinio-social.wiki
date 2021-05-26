# Restaurar la base de datos desde un dump

- Con la app corriendo, parar el contenedor de escrutinio:

`sudo docker stop $(sudo docker ps -q --filter ancestor=escrutinio_social_app )`

- Eliminar la base de datos, por defecto para test en localhost \<username\>=postgres y \<db_name\>=db_name

`dropdb -h 127.0.0.1 -p 5433 -U <username> <db_name>`

- Crear la base de datos, por defecto para test en localhost \<username\>=postgres y \<db_name\>=db_name

`createdb -h 127.0.0.1 -p 5433 -U <username> <db_name>`

- Cambiar el nombre de usuario del dump (si fuera necesario)

`sed -i 's/<dump_user>/<username>/g' <dump_name>.sql`

- Restaurar la base de datos

`psql -h 127.0.0.1 -p 5433 -d <db_name> -U <username> -W -f <dump_name>.sql` 

- Reiniciar la aplicación

`sudo make stop`

`sudo make up`

- Una vez que levantó la app, cambiar la clave de admin


`sudo shell make-app` 
`python manage.py shell_plus`

Dentro del intérprete de python:

```
u=User.objects.get(id=1) 
u.set_password('admin') 
u.save()
```
  

