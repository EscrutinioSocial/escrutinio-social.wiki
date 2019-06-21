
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

### User stories
- [Implementar API REST]
- [Aplicación mobile (Android)]
- [Bot de Telegram]
- [Formulario web para carga de documentos.]

## Épica: Catalogado / Transcripción / Carga / Digitalización de datos
### Transcripcion
Llamamos Catalogar Acta a la tarea de indentificar y registrar a qué mesa corresponde un acta que se encuentra en el sistema.

Llamamos Carga, Transcripción o Digitalización de datos a dar lectura al texto manuscrito en un Acta/Certificado/Telegrama y digitalizarlo para que pueda ser almacenado en la base de datos y computado.

 - Opción 1: El voluntario ve toda el acta, y carga cada uno de los valores en el textbox correspondiente
 - Opción 2: El voluntario ve solo una celda del acta, y escribe el valor (tipo captcha). Lo malo de esto es que si el dato no está dentro de la celda, el voluntario no lo ve.
 - Opción 3: Reconocimiento de imagenes
    - Proyecto RECON de Democracia con Códigos 2013 https://github.com/democraciaconcodigos/recon
    - Deep Learning

**Actualmente en el sistema se encuentra implementada la opción 1**

### Asignación de acta a Voluntario/Fiscal
 - Al Fiscal/Autoridad que subió la imagen debería asignarsele esa mesa para transcribir. 
 - A los Voluntarios que van ingresando deberían asignarseles las mesas que tengan menos lecturas

### Confianza/Validación de las cargas
 - Debería haber alguna estrategia para detectar malos cargadores. Basandose en:
   - Comparación de la carga con el resto de las cargas para esa misma celda
   - Identificar al usuario que carga por su login o IP
 - Ranking de confianza a voluntarios

### User stories
 - [Transcripciones adicionales para una misma mesa]
 - [Soporte para categorías de cargos / cuerpos de boleta]
 - [Login de voluntarios anónimos]
 - [Mejorar vista para carga de resultados]
 - [Asignación de mesas a voluntarios]
 - [Validación de carga de resultados de mesa]
 - [Carga de datos en Centro de Cómputos]
