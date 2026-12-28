---Prueba Data Engineer -----

Gracias por la oportunidad de presentar esta prueba y poder recordar y refrescar conocimientos que tenia "Oxidados".

A continuacion comparto el proceso que realice para el desarrollo de la prueba asignada. Todo esto fue desarrollado en databricks bajo Pyspark y SQL. 

Antes de iniciar, el proceso y una vez se tenga cargado el correspondiente Workbook "PruebaDataEngineer" se debe ejecutar solamente la celda "1. Creacion Catalogo" para crear la estructura y la carpeta "landing" donde se deben colocar los archivos CSV recibidos en el correo. Una vez se tengan cargados se puede proceder a ejecutar "Todo" para llevar el proceso a cabo.

El workbook comprende un total de 16 celdas dentro de las cuales se cuentan las de proceso, unas de validacion entre procesos y finalmente las que responden a las preguntas de negocio.

---Factores a tener en cuenta---
Proceso Bronze

Se crea el catalogo donde se llevara a cabo el proceo de carga, para esta etapa se listan los archivos CSV, se revisa el tipo de dato que contiene para poder identificar posibles errores en la tranformacion de los datos numericos como las llaves primarias y demas. Adicionalmente se realiza conexion a la API de Frankfurter descargando la informacion contenida desde 2024 hasta la ultima fecha que tenga y se almacena en formato Json dentro de la carpeta Landing donde tambien se encuentran los CSV.

Posteriormente se realiza la carga de datos a las tablas bronze, manteniendo la misma estructura e información contenida en cada uno de los archivos. Se mantienen los mismos nombres de campos y de cada archivo en esta etapa.

Como primer punto de control se revisa que el total de registros de cada archivo sea el mismo que sube en cada tabla con el fin de garantizar la NO pérdida de datos.

Posteriormente se comienzan a aplicar las reglas de validación como los registros repetidos, nulos, comas en los campos de valor, adems de unificación de valores como espacios dobles, valores que vienen en minúscula.

Ademas se crea el mapeo de llaves para poder identificar aquellso registros que no cruzan y nos ayudan a identificar y prevenir posibles errores en la carga de la informacion, ademas ayuda a identificar los datos duplicados.

Antes de realizar la carga a las tablas silver, se realizó la creacion de un diccionario con el cual se transforman los nombres de la mayoria de los campos en SAP a nombres entendibles y claros para poder identificar durante el ejercicio. Ademas se renombran las tablas de una manera adecuada para poderlas identificar en cada etapa posterior. De acuerdo con mi investigacion en diferentes sitios y apoyos identifique que los nombres de cada campo en SAP al parecer se encuentran con prefijos en Aleman, por lo cual fue necesario apoyarme en herramientas de IA para poder mapear mejor los campos.

---etapa Silver---

Durante esta etapa se identificó que en la tabla de Material se encontraban registros duplicados donde todos los campos tenian el mismo valor, por esta razon se decidio eliminar uno de los registros de manera automatica y asi unificar los valores. Tambien en pasos anteriores se crearon una serie de funciones que nos apoyan con la unificación de valores y guardado en cada etapa.

Para las tablas que tuvieron problemas como la tabla Facturas con la factura 0009999999 que solo esta en el detalle pero no en la cabecera. Para esto se manejan una serie de tablas "cuarentena" donde se almacenan esos datos y se evita un error que pueda estropear la carga de informacion.

Adicionalmente tambien se crearon tablas cuarentena en material y una de "alerta" para los clientes que no estan registrados en una organización. para este ultimo se crea la tabla pero los registros tambien se cargan en la tabla para que las cifras finales no tengan  incogruencias.

Al momento de la carga en Silver las tablas se renombran con el prefijo Tb y la categoria a la que pertenecenm como ejemplo TbCliente, TbMaterial etc. Además se renombran los campos de cada tabla de acuerdo con lo contenido de el diccionario que se elaboró para este mapeo.

Para la tabla de conversion que se obtuvo desde la API se intento obtener el valor del dolar y asi poder tener tres fuentes de medicion (Moneda Original, Euros y dolares) pero al hacer la comprobación el valor no quedaba correcto.

Respecto a esta tabla tambien se identifico que dias como Sabados y domingos no venian con el valor correspondiente, por lo cual se opto por tomar el valor desde el viernes y asi poder comparar con la fecha de cada factura.

En este paso tambien se crea la tabla de validación de calidad que nos ayuda a responder una de las preguntas finales.

--- Etapa Gold---
Para esta etapa se crea una dimensión de fecha que nos servirá para hacer diferentes filtros y Joins con las tablas como la de factura.

Tambien se obtiene la descripción del producto para poder crear la dimension final de producto.

EN este paso la tabla de factura y cabecera son las mas importantes para los hechos, para ello antes de unirlas se compara el valor de cada cabecera contra el detallado de cada factura, tambien se opta por ajustar las facturas "G2" que para el ejercicio son las notas credito tranformando el valor a negatico y asi evitar posteriores pasos para el calculo neto. (se asume que para ventas las notas credito se restan, se desconoce la manera de calculo para otras areas.).

Finalmente se tienen las celdas de comprobaciones y una de consultas, estas dos celdas nos ayudan a responder las preguntas contenidas en la parte final del ejercicio.









 
