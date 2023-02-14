<p>Método utilizado para consultar una solicitud de validación.</p>
<p>Tipo de Método: POST</p>
<p>Endpoint: <a href=https://demorcs.olimpiait.com:6314/Validacion/ConsultarValidacion</a>https://demorcs.olimpiait.com:6314/Validacion/ConsultarValidacion</p>

### Parámetros de entrada

Nombre | Tipo | Requerido | Max Longitud | Descripción
-- | -- | -- | -- | --
guidConv | String | Si | 36 | Identificador   del convenio
procesoConvenioGuid | String | Si | 36 | Identificador   del proceso convenio
usuario | String | Si | 50 | Usuario   que realizará la consulta
clave | String | Si | 50 | Contraseña   del usuario

### Parámetros de Salida

Nombre | Tipo | Max Longitud | Descripción
-- | -- | -- | --
guidConv | Guid | 36 | Identificador de la   solicitud.
procesoConvenioGuid | Guid | 36 | Identificador del proceso
primerNombre | string | 50 | Primer nombre del ciudadano
segundoNombre | string | 50 | Segundo nombre del ciudadano
primerApellido | string | 50 | Primer apellido del ciudadano
segundoApellido | string | 50 | Segundo apellido del   ciudadano
tipoDoc | string | 10 | Tipo de documento del   ciudadano
numDoc | string | 50 | Número de documento del   ciudadano
Email | string | 100 | Dirección de correo   electrónico del ciudadano
Celular | string | 20 | Numero de celular del   ciudadano.
Asesor | string | 50 | Asesor que creo el proceso
Sede | string | 50 | Código de la sede asociada al   proceso
nombreSede | string | 100 | Nombre de la sede asociada al   proceso
estadoProceso | int | 1 | Tipo del proceso: <br> 1. Enrolamiento <br> 2. Validación.
estadoForense | Int | 1 | Estado revisión Forense: <br>  Null: Sin revisión forense. <br>  1: En revisión forense. <br>  2: Revisión forense   finalizada.
motivoForense | String | 250 | Motivo principal de la   calificación forense.
motivoOpcionalForense | String | 250 | Motivo secundario de la   calificación forense.
observacionesForense | String | 250 | Observaciones forenses.
Aprobado | Bool | N/A | True: Validación exitosa <br> False: Validación no exitosa.
EstadoDescripcion | String | 100 | Devuelve el motivo por el   cual fue rechazado el proceso, para procesos aprobados devuelve que el   proceso “Proceso finalizo correctamente”
MotivoId | In | 3 | Id Motivo de rechazo o aprobación
Cancelado | bool | N/A | True: El proceso esta cancelado <br> False: El proceso no está cancelado
motivoCancelacion | string | 100 | Descripción de la cancelación   del proceso.
Finalizado | Bool | N/A | True: el proceso se encuentra   finalizado. <br> False: el proceso no ha finalizado.
encontradoEnFuente | bool | N/A | True: Datos biométricos   encontrados en base de datos de ReconoserID <br> False: No se encontraron   datos biométricos.
comparacionRostroDocumento | bool | N/A | True: Validación facial   contra la foto del documento correcta.  <br>  False: Validación facial   contra la foto del documento correcta.
scoreRostroDocumento | int | 3 | Score de la validación facial   contra la foto del documento.    Si el valor es -1, la   validación no pudo realizarse.
fechaRegistro | datetime | N/A | Fecha y hora en que se creó   el proceso
fechaFinalizacion | datetime | N/A | Fecha y hora en que finalizó   el proceso.
servicios | Arreglo | N/A | Arreglo de objetos con los   detalles de cada servicio validado.
