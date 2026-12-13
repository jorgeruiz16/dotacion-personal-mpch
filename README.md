# Tablero de Dotación de Personal · MPCH 2027–2030 (borrador v0.7)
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
