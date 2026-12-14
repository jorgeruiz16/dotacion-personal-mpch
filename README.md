# Tablero de Dotación de Personal · MPCH 2027–2030 (borrador v0.10)
Aplicación estática (HTML/CSS/JS) con la misma paleta del Tablero de Gestión de Compromisos.
## Archivos
- index.html
- assets/logo-horizontal.png, assets/logo-vertical.png (los mismos del Tablero de Compromisos)
- .nojekyll (archivo vacío)
## Publicar
Subir a la raíz de un repositorio > Settings > Pages > Deploy from a branch > main / root.
## Datos
(Ver servicio-datos/SEGURIDAD.md: desde v0.10 el tablero ya NO lee la hoja directamente.) Hoja con fila 1: codigo, nombres, dni, genero, nacimiento, modalidad-contractual, cargo, organo, unidad-organica, inicio-vinculo, termino-vinculo.
Fechas dd/mm/aaaa. Término vacío = vínculo sin fecha de término. El DNI nunca se lee ni se muestra.
Configuración al inicio del script: MOSTRAR_NOMBRES, DIAS_ALERTA, SHARE_URL.

La edad se calcula en el navegador a partir de `nacimiento` (dd/mm/aaaa) con la fecha del día en que se consulta; no se guarda en la hoja.

D.L. 1057: escriba en `modalidad-contractual` «CAS indeterminado», «CAS determinado» o «CAS confianza» (también sirve «D.L. 1057 – Confianza», etc.). Si solo dice «CAS» o «D.L. 1057», se clasifica como «Sin precisar».

Botón «Compartir»: usa https://mpch.s.gy/personal (constante SHARE_URL). Verifique que el acortador conserve los parámetros (?m=…&o=…) al redirigir.

D.L. 276: escriba «D.L. 276 – Nombrado» o «D.L. 276 – Contrato permanente»; si solo dice «D.L. 276» se clasifica como «Sin precisar».

## Personas con más de un vínculo (designación temporal)
- Una persona con más de un vínculo (p. ej., nombrada o CAS indeterminado y, además, designada temporalmente en un cargo de confianza) se registra en **dos filas**, con el mismo DNI. Cada fila lleva su propia modalidad, cargo, órgano, unidad, inicio y término.
- La persona se identifica por DNI; si una fila no tiene DNI, se une a la persona del mismo nombre solo si ese nombre tiene un único DNI en la hoja. Dos personas con el mismo nombre y DNI distinto NO se unen.
- Dotación total, género, edad y antigüedad cuentan **personas** (sin duplicar); los gráficos por modalidad, órgano y régimen cuentan cada persona una vez por categoría. La lista muestra cada vínculo y marca «N vínculos».
- Si el género o la fecha de nacimiento están solo en una de las filas, se aplican a todas las de esa persona.
- Filas idénticas (misma persona, modalidad, órgano, unidad, cargo y fechas) se omiten y se avisa en el estado de actualización.
- Para la designación en confianza de personal de carrera, escriba en `modalidad-contractual` «Designado en cargo de confianza» (se muestra como «Designación temporal (confianza)») o la modalidad que corresponda (p. ej., «CAS confianza»).

## v0.10
Se eliminó la dependencia de Google Fonts (bloqueaba el primer pintado y podía dejar la página en blanco si la red tardaba o filtraba fonts.googleapis.com). Se agregó mensaje de «Cargando datos…» y aviso si ocurre un error de script. Se puede borrar assets/logo-vertical-completo.png (no se usa).

## v0.10 · Seguridad
- El tablero consume un servicio de datos (Apps Script) que entrega solo datos sanitizados; la hoja queda privada y su ID ya no está en el código.
- Se muestra solo primer nombre + primer apellido (penúltima palabra; incluye partículas «de la», «del»).
- Se eliminaron DNI, fecha de nacimiento y nombre completo del cliente. Configure `API_URL`.
- `servicio-datos/` NO debe subirse al repositorio público de la página (solo se pega en Apps Script).
