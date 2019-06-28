
# Idea general

En cuanto un fiscal o autoridad de mesa tiene actas, les saca fotos y las "sube" utilizando alguna interfaz (web, App mobile, las manda a un mail o por whatsapp). Cada una de esas actas quedan en cola para ser procesadas por voluntarios que están online (via web o app).  
A los voluntarios se les van asignando tareas que pueden ser: 
  * Catalogar acta: identificar de qué mesa es.
  * Cargar acta: Transcribir el contenido de la imagen
El sistema va regulando cuales priorizar, en funcion de las actas disponibles y la informacion ya relevada. Los datos que se releven se pueden contrastar con los oficiales a medida que estén disponibles. 

## Roles

- Administrador: tiene acceso al `/admin` y permisos de superusuario para todos los modelos. Puede ver resultados. 
- Voluntari@ data-entry: utiliza la interfaz de carga de datos (reciben fotos y llenan formulario o avisan sobre un problema)
  - Voluntario identificado (puede ser un fiscal)
  - Voluntario anónimo (se puede pedir login con google o facebook ¿? )
- Fiscales: suben/envian fotos de los documentos asociados a una mesa que permiten la carga de datos. Por el momento está implementada la carga vía interfaz web.
- Usuario anónimo: Puede ver resultado una vez que se habilita la visualización


## Épica: Subida de Documentos

En cuanto un fiscal o autoridad de mesa tiene actas, les saca fotos y las "sube" via web/app o las manda a un "centro de carga" (por mail o por whatsapp). Al subir la imagen _se podría_ hacer un etiquetado mínimo (de qué distrito/mesa es).

### Tipos de documentos que se pueden subir
Sería bueno que varios partidos y autoridades de mesa usen el sistema, por lo que podrían subirse varias imágenes de un mismo documento. 

Se debería permitir subir foto de cualquiera de los documentos que se generan durante un escrutinio de mesa, en orden de importancia son:
 - Acta de Escrutinio,
 - Certificado de Escrutinio,
 - Telegrama,
 - ¿Acta de fiscal? Esta es la copia que se lleva cada fiscal, que probablemente también tenga la firma de los otros fiscales y el presidente

### User stories / Issues
- [#40 Confirmación de acta entregada por mail](https://github.com/OpenDataCordoba/escrutinio-social/issues/40)
- [#72 US: API REST para cargar documentos](https://github.com/OpenDataCordoba/escrutinio-social/issues/72)
- [#73 Aplicación mobile (Android)](https://github.com/OpenDataCordoba/escrutinio-social/issues/73)
- [#74 Bot de Telegram](https://github.com/OpenDataCordoba/escrutinio-social/issues/74)
- [#75 Formulario web para carga de documentos.](https://github.com/OpenDataCordoba/escrutinio-social/issues/75)

## Épica: Catalogado / Digitalización de datos / Comprobación de cargas
### Transcripcion
Llamamos Catalogar Acta a la tarea de indentificar y registrar a qué mesa corresponde un acta que se encuentra en el sistema.

Llamamos Carga, Transcripción o Digitalización de datos a dar lectura al texto manuscrito en un Acta/Certificado/Telegrama y digitalizarlo para que pueda ser almacenado en la base de datos y computado.

 - Opción 1: El voluntario ve toda el acta, y carga cada uno de los valores en el textbox correspondiente
 - Opción 2: El voluntario ve solo una celda del acta, y escribe el valor (tipo captcha). Lo malo de esto es que si el dato no está dentro de la celda, el voluntario no lo ve.
 - Opción 3: Reconocimiento de imagenes
    - Proyecto RECON de Democracia con Códigos 2013 https://github.com/democraciaconcodigos/recon
    - Deep Learning

**Actualmente en el sistema se encuentra implementada la opción 1**

Llamamos Comprobación de Carga o Chequeo de mesa, a dar lectura a una fotografía de un acta y comprobar que la transcripción realizada por otro usuario sea correcta



### Asignación de acta a Voluntario/Fiscal
 - Al Fiscal/Autoridad que subió la imagen debería asignarsele esa mesa para transcribir. 
 - A los Voluntarios que van ingresando deberían asignarseles las mesas que tengan menos lecturas

### Confianza/Validación de las cargas
 - Debería haber alguna estrategia para detectar malos cargadores. Basandose en:
   - Comparación de la carga con el resto de las cargas para esa misma celda
   - Identificar al usuario que carga por su login o IP
 - Ranking de confianza a voluntarios

### User stories / Issues
 - [#51 Permitir multiples cargas para la misma mesa-categoria](https://github.com/OpenDataCordoba/escrutinio-social/issues/51)
 - [#10 vista de resultados de mesa + Observar acta](https://github.com/OpenDataCordoba/escrutinio-social/issues/10)
 - [#76 Carga de datos en Centro de Cómputos](https://github.com/OpenDataCordoba/escrutinio-social/issues/76)

 - [Transcripciones adicionales para una misma mesa]
 - [Soporte para categorías de cargos / cuerpos de boleta]
 - [Login de voluntarios anónimos]
 - [Mejorar vista para carga de resultados]
 - [Asignación de mesas a voluntarios]
 - [Validación de carga de resultados de mesa]


## Épica: Visualización de resultados
 - Visualización de resultados similar al sitio oficial
 - Visualización de resultados de cargos locales
 - Visualización por Frente / Interna
 - Visualización de Resultados cargados por los fiscales de una determinada fuerza política.
 - Visualización de resultados de Mesa
 - Geo-Visualización sobre mapa http://democraciaconcodigos.github.io/proyectos/
 - Tablero de control: Permite visualizar una tabla con todas las mesas de una región (ciudad) coloreandolas por estado (sin foto, foto subida pero no transcripta, menos de N=3 transcripciones, más de N transcripciones)

### User Stories / Issues
  - [#10 vista de resultados de mesa](https://github.com/OpenDataCordoba/escrutinio-social/issues/10)
  - [#47 API de resultados](https://github.com/OpenDataCordoba/escrutinio-social/issues/47)
  - [#46 Refactor de Resultados](https://github.com/OpenDataCordoba/escrutinio-social/issues/46)


## Épica: Dashboard
 - Panel de estado de mesas: cuáles tienen actas ya subidas y cuáles no; cuáles mesas fueron fiscalizadas, cuales no, y cuales presentan ambigüedades o conflictos.
 - Usuarios online, usuarios diferentes.
 - Cantidad de mesas cargadas
 - Cantidad de mesas "en espera"
 - Visualización sintética de resultados: ej, porcentaje de las dos primeras fuerzas hasta el momento por categoría.
 - Estadisticas y control
   - Vista de datos por usuario:
     - Qué mesas cargó un usuario determinado, con enlace a "la carga"
     - Para cada "carga" de un usuario, mostrar un indicador que informe sobre la ¿exactitud? es esa carga.
   - Vista de datos por Mesa: lista de usuario que cargaron datos para esa mesa, con enlace a "la carga" e indicador de la ¿exactitud? de cada carga.
   - Vista de usuarios y confianza: Lista los usuarios que están dentro de las cargas confiables y usuarios con cargas no confiables
   - Vista de mesas y resumen de cargas iguales (confiables) vs cargas distintas


## Comparación con sistema oficial
 - Buscar algún proyecto existente que haga esto
 - Registrar avance de carga para una ciudad puntual
 - Registrar cuándo suben cada mesa/telegrama

## Sindicación de servidores
El sistema podría pensarse desde el principio como una red de servidores que cubran regiones y aporten los datos resumidos a un sistema central, o de forma distribuida se pasen los datos en un esquema p2p o mesh.

  - [#52  Consolidación de datos desde multiples instancias](https://github.com/OpenDataCordoba/escrutinio-social/issues/52)

## Ideas

# Historias
## Historias de usuario

(todo)
- Como <A> quiero <X...> 


