<p>Método utilizado para guardar o actualizar documento</p>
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

### Parámetros de salida

Nombre | Tipo | Max Longitud | Descripción
-- | -- | -- | --
guidBioAnv | String | 36 | Identificador del documento Anverso
guidBioRev | String | 36 | Identificador   del documento Reverso
anvExitoso | Boolean | N/A | Validación exitosa del Anverso
revExitoso | Boolean | N/A | Validación exitosa del Reverso
anvMensaje | String | 1000 | Mensaje de la validación del Anverso
revMensaje | String | 1000 | Mensaje de la validación del Reverso
esExitosa | Boolean | bool | Campo donde se confirma si la prueba fue exitosa o no
