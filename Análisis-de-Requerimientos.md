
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
