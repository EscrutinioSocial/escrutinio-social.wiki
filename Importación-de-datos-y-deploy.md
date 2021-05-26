# Pasos

1. Borrar el distrito de prueba de la BD.
1.  `./importar_circuitos.sh`, que lee `circuitos.csv` y crea circuitos, secciones y distritos de todo el país.
1. `./importar_mesas_y_escuelas.sh`, que lee `escuelas.csv` y crea las mesas y escuelas.
1. Asegurar que los colores de las categorías sean legibles sobre el fondo.
1. `./importar_categorias_generales.sh`, que lee `categorias_generales.csv` y crea las categorías generales.
1. Agregar las imágenes de las categorías generales.
1. `./importar_categorias.sh`, que lee `categorias.csv` y crea las categorías que se votan en todo el país, las provinciales y las distritales. A su vez, las asocia a las mesas correspondientes.
1. `./importar_opciones.sh`,que lee `partidos_y_opciones.csv` y crea las opciones partidarias asociándolas a las categorías correspondientes.
1. `./manage.py setup_opciones_basicas`, que crea blancos, nulos, etc. y los asocia a todas las categorías.
1. Setear prioridades de scheduling. `./setear_prioridades_scheduling.sh` que lee `prioridad_scheduling.csv` donde hay una sección por renglón y los tres naturales que indican las prioridades como se explica en [Scheduling](Scheduling).
1. `./manage.py crear_agrupacion_circuitos_proyeccion tecnica`, que crea agrupaciones de circuitos para proyecciones. `tecnica` es el nombre de la proyección como argumento y se puede indicar el mínimo de mesas con `--mesas N` (default 7, no puede ser menor que 3).
1. Borrar usuarios ub, visualizador, visualizador_sensible, validador, supervisor y fiscalbot.
1. Cambiar pass al usuario de admin.
1. Importar los usuarios de la base que corresponda y asegurarse que no queden como `is_staff=True`.
1. Crear usuarios admin para todxs los admines reales.
1. Crear el directorio `media/` y sus subdirectorios y darle permisos al usuario del webserver. *No es necesario en el entorno AWS*
1. [Configurar Sentry] en el `local_settings.py`.
1. Configurar `local_settings.py` si es necesario.
1. Setear `PAUSA_CONSOLIDACION` en 1 segundo.
1. Poner a correr `./manage.py consolidar_identificaciones_y_cargas`
