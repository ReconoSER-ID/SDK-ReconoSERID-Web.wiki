<p>Método utilizado para generar o actualizar una solicitud de validación</p>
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

### Parámetros de salida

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
