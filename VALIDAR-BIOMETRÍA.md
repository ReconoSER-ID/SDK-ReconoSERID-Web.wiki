<p>Método ejecutado Cuando <strong>estadoProceso</strong> tiene un valor de 2 lo cual implica que el usuario ya se encuentra enrolado en el aplicativo</p>
<p>Endpoint: <a href=https://demorcs.olimpiait.com:6317/ValidarBiometria</a>https://demorcs.olimpiait.com:6317/ValidarBiometria</p>
<p>Tipo de Método: POST</p>

### Parámetros de entrada

Nombre | Tipo | Requerido | Max Longitud | Descripción
-- | -- | -- | -- | --
guidCiudadano | String | Si | 36 | Identificador   del Ciudadano
guidProcesoConvenio | Int | Si | 36 | Identificador   del proceso convenio
idServicio | String | Si | 1 | Tipos de servicios: <br> 5: Biometría Facial
subTipo | String | Si | 10 | Tipos de subtipos: <br> 5: Biometría Facial <br> Subtipo: Frontal.
biometría | String | Si | Varchar(max) | Imagen en B64  <br> Características: <br> · Resolución mínima 640x480. <br> · Distancia entre pupilas 90px. <br>   · Rostro centrado.  <br> Evitar objetos en el   rostro.
formato | String | Si | 10 | Formato de la imagen: <br> · JPG <br> · PNG

### Parámetros de salida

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
código | String | 4 | Código Error
descripción | String | 1000 | Descripción Error
