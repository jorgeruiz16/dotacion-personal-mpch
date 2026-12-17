# Estado situacional del personal · MPCH 2027–2030 (borrador v0.18)
Aplicación estática (HTML/CSS/JS) con la misma paleta del Tablero de Gestión de Compromisos.
## Archivos
- index.html
- assets/logo-horizontal.png, assets/logo-vertical.png (los mismos del Tablero de Compromisos)
- .nojekyll (archivo vacío)
## Publicar
Subir a la raíz de un repositorio > Settings > Pages > Deploy from a branch > main / root.
## Datos
Hoja con fila 1: codigo, nombres, dni, genero, nacimiento, modalidad-contractual, cargo, organo, unidad-organica, inicio-vinculo, termino-vinculo.
Fechas dd/mm/aaaa. Término vacío = vínculo sin fecha de término. El DNI nunca se lee ni se muestra.
Configuración al inicio del script: MOSTRAR_NOMBRES, DIAS_ALERTA, SHARE_URL.

La edad se calcula en el navegador a partir de `nacimiento` (dd/mm/aaaa) con la fecha del día en que se consulta; no se guarda en la hoja.

D.L. 1057: escriba en `modalidad-contractual` «CAS indeterminado», «CAS determinado» o «CAS confianza» (también sirve «D.L. 1057 – Confianza», etc.). Si solo dice «CAS» o «D.L. 1057», se clasifica como «Sin precisar».

Botón «Compartir»: usa https://mpch.s.gy/personal (constante SHARE_URL). Verifique que el acortador conserve los parámetros (?m=…&o=…) al redirigir.

D.L. 276: escriba «D.L. 276 – Nombrado» o «D.L. 276 – Contrato permanente»; si solo dice «D.L. 276» se clasifica como «Sin precisar».

## Personas con más de un vínculo (designación temporal)
- Una persona con más de un vínculo (p. ej., nombrada o CAS indeterminado y, además, designada temporalmente en un cargo de confianza) se registra en **dos filas**, con el mismo DNI. Cada fila lleva su propia modalidad, cargo, órgano, unidad, inicio y término.
- La persona se identifica por DNI; si una fila no tiene DNI, se une a la persona del mismo nombre solo si ese nombre tiene un único DNI en la hoja. Dos personas con el mismo nombre y DNI distinto NO se unen.
- Dotación total, género, edad y tiempo de servicio cuentan **personas** (sin duplicar); los gráficos por modalidad, órgano y régimen cuentan cada persona una vez por categoría. La lista muestra cada vínculo y marca «N vínculos».
- Si el género o la fecha de nacimiento están solo en una de las filas, se aplican a todas las de esa persona.
- Filas idénticas (misma persona, modalidad, órgano, unidad, cargo y fechas) se omiten y se avisa en el estado de actualización.
- Para la designación en confianza de personal de carrera, escriba en `modalidad-contractual` «Designado en cargo de confianza» (se muestra como «Designación temporal (confianza)») o la modalidad que corresponda (p. ej., «CAS confianza»).

## v0.18
Se eliminó la dependencia de Google Fonts (bloqueaba el primer pintado y podía dejar la página en blanco si la red tardaba o filtraba fonts.googleapis.com). Se agregó mensaje de «Cargando datos…» y aviso si ocurre un error de script. Se puede borrar assets/logo-vertical-completo.png (no se usa).

## v0.18 · Nombres abreviados
- El tablero muestra solo primer nombre + primer apellido (penúltima palabra; incluye partículas «de la», «del»). El nombre completo no se conserva en la memoria de la página ni se muestra en ninguna vista.
- Para identificar personas con más de un vínculo se usa un identificador interno calculado en el navegador (no se muestra). Aviso: la hoja sigue leyéndose directamente; mientras esté compartida con enlace, sus datos (DNI, nombres completos) siguen accesibles desde la propia hoja.

## v0.18
- Cabecera en azul institucional #00528C con logotipo en tarjeta blanca, círculos decorativos y borde ondulado.
- Dotación total con ícono de personas.
- Se eliminaron los gráficos de Género, Estructura por edad y Estado del vínculo.

## v0.18
- Corrección de nombres con apellidos compuestos («de la Cruz», «La Torre», «del Águila», «San Martín», «Pérez y Soto»). Las partículas se agrupan con su apellido; «del Carmen», «del Pilar», «de los Ángeles»… se tratan como parte del nombre.

## v0.18
- La caja «Dotación total» cuenta solo personas con al menos un vínculo vigente a la fecha de la visita (excluye vínculos con término anterior a hoy). Indica cuántas personas con vínculo concluido quedan fuera. El resto de indicadores y gráficos no cambia.

## v0.18 · Tiempo de servicio
- «Antigüedad» pasa a llamarse **tiempo de servicio** en toda la herramienta.
- Nuevo gráfico **D.L. 1057 determinado** (entre «Régimen D.L. 1057 (CAS)» y «Dotación por órgano»): tramos anuales de tiempo de servicio, solo CAS Determinado con vínculo vigente (excluye concluidos y CAS de confianza). Selector: *A la fecha de hoy* / *Al término del vínculo* (usa `termino-vinculo` de cada fila).
- La lista muestra el tiempo de servicio de cada vínculo a la fecha de hoy y al término. Se mide desde `inicio-vinculo` (serie continua); el día de término cuenta completo.
- Sin alertas ni semáforos por tope de años.

### Columna `acciones` (no se usa en la herramienta)
La herramienta solo lee las columnas conocidas y **nunca carga** `acciones`. Sin embargo, mientras la hoja siga compartida como «Cualquier persona con el enlace», esa columna es legible desde la propia hoja. Riesgo aceptado hasta cerrar la versión con servicio intermedio (hoja privada).

## v0.18
- Gráfico «D.L. 1057 determinado»: la frase de resumen usa el mismo formato que las demás tarjetas («**N** vínculos vigentes de D.L. 1057 determinado»).
- Cada barra del gráfico (Menos de 1 año, 1 año, 2 años…) es clicable y filtra a los CAS determinados vigentes con ese tiempo de servicio, según el selector activo (a la fecha de hoy / al término del vínculo). El filtro aparece como etiqueta, se puede quitar y se guarda en el enlace (`?t=`).
- Versión web: «Dotación por órgano» y «Tiempo de servicio» tienen el mismo tamaño y van una al lado de la otra.

## v0.18
- Nuevo título: **Estado situacional del personal**. Subtítulo: **MPCH · Situación al cierre de la gestión 2023–2026**. Se quitó «Recursos humanos · Gobierno Provincial 2027–2030».
- En el listado (tarjetas y tabla), los campos sin información en la hoja muestran «—» en lugar de «Sin dato» o «Sin unidad orgánica» (modalidad, órgano, unidad, cargo, edad, inicio, término y tiempo de servicio). Los gráficos y filtros conservan sus etiquetas.

## v0.18 · Mejoras para celular
- **Barra inferior flotante** (solo celular/tablet): fondo azul institucional, esquinas redondeadas, sombra marcada y sección activa resaltada en blanco. La página deja espacio para que no tape el contenido.
- **Resumen** ahora equivale a «Volver al inicio»: cierra el listado, elimina los filtros y sube al inicio. El botón activo cambia entre Resumen y Personal según la vista.
- **Búsqueda en Filtros:** la tecla «Buscar» del teclado oculta el teclado, cierra el panel y muestra el listado filtrado. El botón muestra «Ver resultados (N)» actualizado mientras se escribe, y el panel se ajusta al área visible para que el botón no quede tras el teclado. Se agregó una pequeña espera al escribir.
- Se retiró la línea «Datos actualizados al…» del subtítulo; la fecha de actualización queda en la cabecera junto al botón Actualizar.
