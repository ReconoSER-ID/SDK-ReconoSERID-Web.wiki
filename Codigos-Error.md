# SolicitudValidacionEstado

Código | Descripción
-- | --
400 | BAD_REQUEST-Error   al crear ciudadano: El número de Documento es Invalido.
310 | Convenio no   encontrado.
311 | El usuario ha   realizado más del número permitido de transacciones diarias.
312 | El usuario ha   realizado más del número permitido de transacciones mensuales
313 | Las transacciones se   agotaron para este convenio o este usuario.
314 | Tipo de documento no   encontrado.
315 | El convenio no posee   permisos para el método SolicitudValidacion.
316 | El usuario   ({Usuario}) no posee permisos para el método SolicitudValidacion.
317 | Servicio ANI no está   disponible.
318 | Documento no   encontrado en ANI.
319 | Formato número de   documento invalido.
320 | El número de   Documento es Invalido.
321 | El documento   ingresado no es válido, el mismo se encuentra cancelado.
322 | El ciudadano no es   válido.
323 | Error al crear   ciudadano.
324 | El ciudadano no está   Activo.
325 | No fue posible   consultar la base de datos de Rostros.
326 | No fue posible   generar el proceso. Intente nuevamente.
327 | Error WhatsApp   Servicie.
999 | Error no   parametrizado o no encontrado en la lista.

# Guardar Biometría

Código | Descripción
-- | --
100 | Ciudadano   no encontrado.
101 | Ocurrió   un error al validar la Biometría, Contacte con el administrador.
103 | El   proceso no se encontró.
104 | El   convenio no existe.
105 | Las   transacciones se agotaron para este convenio o este usuario.
108 | No   se ha definido un score para validación rostro documento.
110 | Servicio   AntiSpoofing no encontrado.
111 | Error   al obtener el token de AntiSpoofing.
112 | Error   en el proceso de leer y validar la imagen o el video real.
113 | Error   al guardar el log de la validación de antiSpoofing
114 | Error   en el servicio de validación de antiSpoofing
115 | La   imagen no corresponde a una persona real.
116 | La imagen no es un rostro o hay más de uno,   Biometría no es válida.
117 | Error   al intentar guardar los datos de biometría.
118 | Servicio   del ciudadano no se pudo actualizar en base de datos.
600 | No   se detecta un rostro en la imagen, reintente nuevamente.
620 | Error   interno.
601 | Los   niveles de luz son demasiado altos, por favor ubíquese en un lugar con una   iluminación adecuada y reintente nuevamente.
602 | Los   niveles de luz son demasiado bajos, por favor ubíquese en un lugar con una   iluminación adecuada y reintente nuevamente.
603 | Por   favor ubíquese preferiblemente en un lugar con fondo claro y reintente   nuevamente.
604 | Por   favor ubíquese en un lugar con mejor iluminación y reintente nuevamente.
605 | Evite   fotos a contraluz o con sobreexposición a la misma, reintente nuevamente.
606 | No   se detecta un rostro en la imagen, reintente nuevamente.
607 | Imagen   desenfocada o con poca nitidez, reintente nuevamente.
608 | La   cara está muy lejos o muy cerca, por favor tome distancia con la cámara o   acérquela un poco.
609 | la   imagen no tiene una buena resolución.
610 | El   rostro esta de perfil, por favor tomar la foto con la cara de frente a la   cámara.
611 | El   rostro no está centrado.
999 | Error   no controlado
951 | No   tiene más reintentos posibles

# Guardar Documento Ambas Caras

Código | Descripción
-- | --
100 | Ciudadano no   encontrado.
101 | Ocurrió un   error al validar la Biometría, Contacte con el administrador.
103 | El proceso no   se encontró.
104 | El convenio   no existe.
105 | Las   transacciones se agotaron para este convenio o este usuario.
108 | No se ha definido   un score para validación rostro documento.
111 | Error al   obtener el token de AntiSpoofing.
117 | Error al   intentar guardar los datos de biometría.
800 | Ocurrió un   error inesperado.
801 | No fue   posible identificar un rostro en el documento.
802 | No fue   posible leer la información del documento (OCR).
803 | Error de   validación tipo de documento no válido.
804 | Error de   validación documento no válido para Nacionalidad.
805 | No fue   posible leer los nombres en el documento.
806 | No fue   posible leer el número de documento.
807 | Error de   validación en la fecha de Expedición
808 | Error de   validación en la fecha de Vencimiento
809 | No tiene más   reintentos posibles
810 | Error de   validación en la fecha de Nacimiento
811 | El documento   no tiene la calidad suficiente, intente nuevamente.
812 | Error de   validación cédula extranjera para País.
813 | Error de   validación cédula extranjera para Fechas.
814 | Documento   expiró.
815 | Error de   validación cédula extranjera para Edad.
816 | Error de   lectura para pasaporte (OCR).
817 | Error de   validación Pasaporte para País.
818 | Error de   validación Pasaporte para Fechas.
819 | Error de   validación Pasaporte para Edad.
821 | No fue   posible leer las fechas en el documento.
822 | No fue posible   leer los apellidos en el documento.
823 | Error de   validación documento no válido para Edad.
824 | Error de   validación, Id no encontrado.
825 | Error de   validación, Clave de elector no encontrada.
826 | Error de   validación, Número Ocr no encontrado.
827 | Error de   validación, Fecha de registro no encontrada.
828 | No fue   posible leer la información del documento (Barcode).
830 | No existe una   imagen para validar que corresponda a la persona.
820 | El documento   no supero los filtros de seguridad.
600 | No se detecta   un rostro en la imagen, reintente nuevamente.
951 | No tiene más   reintentos posibles
952 | Validación   enviada a central forense.



<!--EndFragment-->
</body>

</html>
