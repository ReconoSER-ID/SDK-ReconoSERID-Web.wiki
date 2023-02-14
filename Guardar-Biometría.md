<p>Método utilizado para capturar la selfi de la persona con ayuda de los siguiente parámetros obtenidos de los anteriores métodos 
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
