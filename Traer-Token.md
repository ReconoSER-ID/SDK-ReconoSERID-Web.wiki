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
