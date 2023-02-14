# Descripción 

<p>El sistema brinda la mayor cantidad de información posible al cliente para que este pueda determinar la identidad del ciudadano</p>


# Metodos

## TraerToken
<p>Tipo de Método: POST</p>
<p>Descripción: Método para solicitar un Token que permite habilitar todos los métodos de la API </p>
<p>Endpoint: <a href=https://demorcs.olimpiait.com:6314/TraerToken>https://demorcs.olimpiait.com:6314/TraerToken</a></p>

### Parámetros de entrada

Nombre | Tipo | Max longitud | Requerido | Descripción
-- | -- | -- | -- | --
"clientId": | String | 50 | Si | Usuario
"clientSecret": | String | 50 | Si | Contraseña

<br>

### Parámetros de salida

Nombre | Tipo | Max Longitud | Descripción
-- | -- | -- | --
accessToken | String | 1000 | Token de acceso
refreshToken | String | 100 | Null
errorDescription | String | 3000 | Null
expiresIn | Integer | 4 | Tiempo en el que expira el Token

<br>

## Solicitud Validación Estado
<p>Método para generar o actualizar una solicitud de validación</p>
<p>Tipo de Método: POST</p>
<p>Endpoint: <a href=https://demorcs.olimpiait.com:6314/Validacion/SolicitudValidacionEstado</a>https://demorcs.olimpiait.com:6314/Validacion/SolicitudValidacionEstado</p>

### Parámetros de entrada

Nombre | Tipo | Requerido | Max Longitud | Descripción
-- | -- | -- | -- | --
guidConv | String | Si | 36 | Identificador   del convenio
tipoValidacion | Int | Si | 1 | Notificación al   ciudadano  <br>  -1: Ninguno <br> -2: Correo <br> -3: SMS <br> -4: Ambos
procesoWhatsapp | Bool | No | N/A | True o False,   para envío del proceso mediante OnBoarding WhatsApp, es excluyente con él   envió de Link mediante SMS y MAIL del parámetro “Tipo Validación”.
asesor | String | No | 50 | Nombre   del asesor que se entregó con las credenciales del convenio
sede | String | No | 50 | Código   de sede que se entregó con las credenciales del convenio.
tipoDoc | String | Si | 10 | Tipo   de documento del ciudadano al que se realiza la validación. <br> CC – Cedula de ciudadanía <br> CE – Cedula Extranjería <br> PP – Pasaporte <br> RUMV - Permiso por protección temporal <br> PEP – Permiso especial de permanencia
numDoc | String | Si | 20 | Número   de documento del ciudadano al que se realiza la validación.
email | String | No | 100 | Correo   Electrónico del cliente al cual se le desea enviar el link para realizar el   OnBoarding.
prefCelular | String | No | 4 | Prefijo   del país, no requerido para Colombia, para otros países Ej:  52 para Mexico
celular | String | No | 16 | Teléfono   celular del cliente al cual se le desea enviar el link para realizar el   OnBoarding.
usuario | String | Si | 50 | Username   entregado vía correo.
clave | String | Si | 50 | Clave   entregada vía correo.

<br>

### Parámetros de Salida

Nombre | Tipo | Max Longitud | Descripción
-- | -- | -- | --
procesoConvenioGuid | Guid | 36 | Identificador   del proceso
url | string | 100 | Ruta   de para la validación
estadoProceso | Int | 1 | Estado   del proceso,   1   para Enrolamiento   2   para Autenticación
guidCiudadano | Guid | 36 | Identificador   del ciudadano
esExitosa | Bool | N/A | Transacción   Exitosa
errorEnTransaccion | Object | N/A | Error   de la transacción
Código | Int | 3 | Código   Error
Descripción | String | 1000 | Descripción   Error

<br>

## Guardar Biometría

<p>Método para capturar la selfi de la persona para ello requeriremos de tres parámetros de los pasos anteriores
<br>
 1. procesoConvenioGuid
<br>
 2. guidCiudadano
<br>
 3. estadoProceso</p>

<p>Endpoint: <a href=https://demorcs.olimpiait.com:6317/GuardarBiometria</a>https://demorcs.olimpiait.com:6317/GuardarBiometria</p>
<p>Tipo de Método: POST</p>

### Parámetros de entrada

Nombre | Tipo | Requerido | Max Longitud | Descripción
-- | -- | -- | -- | --
guidCiu | String | Si | 36 | Identificador   del Ciudadano
idServicio | Int | Si | 1 | Tipos de servicios: <br> 5: Biometría Facial
subtipo | String | Si | 10 | Tipos de subtipos: <br> 5: Biometría Facial <br> Subtipo: Frontal.
valor | String | Si | Varchar(Max) | Imagen en B64 <br>   Características: <br> · Resolución mínima 640x480. <br> · Distancia entre pupilas 90px. <br> · Buena iluminación. <br> · Rostro centrado. <br> · Evitar objetos en el rostro.
formato | String | Si | 10 | Formato de la imagen: <br> · JPG <br> · PNG
usuario | String | Si | 50 | Usuario que hace el   proceso

### Parámetros de Salida

Nombre | Tipo | Max Longitud | Descripción
-- | -- | -- | --
guidBio | String | 36 | Identificador   de la biometría
respuestaTransaccion | String |   | Objeto   con la Respuesta
esExitosa | Bool |   | True   para transacción exitosa    False   para transacción fallida
errorEntransaccion | Objeto |   | Objeto donde se almacena el error
Código | String | 4 | Código Error
Descripción | String | 1000 | Descripción Error

<br>

## VALIDAR BIOMETRÍA

<p>Método ejecutado Cuando <strong>estadoProceso</strong> tiene un valor de 2 lo cual significa que el usuario ya se encuentra enrrolado en el aplicativo</p>
<p>Endpoint: <a href=https://demorcs.olimpiait.com:6317/ValidarBiometria</a>https://demorcs.olimpiait.com:6317/ValidarBiometria</p>
<p>Tipo de Método: POST</p>

### Parámetros de Entrada

Nombre | Tipo | Requerido | Max Longitud | Descripción
-- | -- | -- | -- | --
guidCiudadano | String | Si | 36 | Identificador   del Ciudadano
guidProcesoConvenio | Int | Si | 36 | Identificador   del proceso convenio
idServicio | String | Si | 1 | Tipos de servicios: <br> 5: Biometría Facial
subTipo | String | Si | 10 | Tipos de subtipos: <br> 5: Biometría Facial <br> Subtipo: Frontal.
biometria | String | Si | Varchar(max) | Imagen en B64  <br> Características: <br> · Resolución mínima 640x480. <br> · Distancia entre pupilas 90px. <br>   · Rostro centrado.  <br> Evitar objetos en el   rostro.
formato | String | Si | 10 | Formato de la imagen: <br> · JPG <br> · PNG

### Parámetros de Salida

Nombre | Tipo | Max Longitud | Descripción
-- | -- | -- | --
esValido | String | N/A | Campo donde se   confirma si la biometría es valida
resultado | String | 4 | Si   el resultado es exitoso, la respuesta es “OK” y si no es “FAIL”
intentos | String | 2 | Números   de intentos realizados
score | String | 3 | Puntuación de   la Biometría
codigoProceso | String | N/A | Código   del proceso
respuestaTransaccion | String | N/A | Objeto   con la Respuesta
esExitosa | String | N/A | True   para transacción exitosa <br> False   para transacción fallida
errorEntransaccion | String | N/A | Objeto donde se almacena el error
codigo | String | 4 | Código Error
descripcion | String | 1000 | Descripción Error

<br>

## Guardar Documento Ambas Caras

<p>Método para guardar o actualizar documento</p>
<p>Endpoint: <a href=https://demorcs.olimpiait.com:6317/GuardarDocumentoAmbasCaras</a>https://demorcs.olimpiait.com:6317/GuardarDocumentoAmbasCaras</p>
<p>Tipo de Método: POST</p>

### Parámetros de entrada

Nombre | Tipo | Requerido | Max Longitud | Descripción
-- | -- | -- | -- | --
guidConv | String | Si | 36 | Identificador   del convenio
guidProcesoConvenio | Int | Si | 36 | Identificador   del proceso convenio
guidCiu | String | Si | 36 | Identificador   del Ciudadano
datosAdi | String | Si | 10 | Tipo   de documento: <br> CC – Cedula de   ciudadanía <br>  CE – Cedula Extranjería <br>  PP – Pasaporte <br>  RUMV   -   Permiso por protección temporal <br> PEP – Permiso especial de permanencia
anverso.valor | String | Si | Varchar(Max) | B64   del documento lado frontal <br> Características: <br> · Resolución recomendada Full HD <br>  · Fotografías claras y bien enfocadas. <br>  · Evitar reflectancias en especial sobre el rostro y los datos del ciudadano. <br>  · Permitir visualizar   los bordes del documento. <br>  · Ubicar documento sobre un fondo uniforme.
anverso.formato | String | Si | 10 | Formato   de imagen: <br> · JPG <br>  · PNG
reverso.valor | String | Si | Varchar(Max) | B64 del documento lado posterior: <br>  Características: <br>  · Resolución   recomendada Full HD <br>  · Fotografías claras y bien enfocadas. <br> · Evitar   reflectancias en especial sobre el barcode y los datos del ciudadano. <br>  · Permitir visualizar   los bordes del documento. <br>  · Ubicar documento   sobre un fondo uniforme.
reverso.formato | String | Si | 10 | Formato   de imagen: <br>  · JPG <br>  · PNG

### Parámetros de Salida

Nombre | Tipo | Max Longitud | Descripción
-- | -- | -- | --
guidBioAnv | String | 36 | Identificador del documento Anverso
guidBioRev | String | 36 | Identificador   del documento Reverso
anvExitoso | Boolean | N/A | Validación exitosa del Anverso
revExitoso | Boolean | N/A | Validación exitosa del Reverso
anvMensaje | String | 1000 | Mensaje de la validación del Anverso
revMensaje | String | 1000 | Mensaje de la validación del Reverso
esExitosa | Boolean | bool | Campo donde se confirma si la prueba fue exitosa o no

<br>

## Validar Resultados

<p>Método para consultar una solicitud de validación.</p>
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

<br>

# Diagrama Secuencial

![Flujo validador](https://github.com/ReconoSER-ID/SDK-ReconoSERID-Web/blob/master/Imagenes%20documentacion/flujo%20validador.png)













































































































































































































































































































































































































































































































































































































































































































































































