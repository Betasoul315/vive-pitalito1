# Vive Pitalito — Fase 5 | candidata V1.0

Aplicación estática bilingüe del curso Aplicaciones Multimedia (213026), UNAD. Se mantuvieron las 24 experiencias, ocho subsecciones y cuatro categorías de la base original, así como la identidad visual y páginas existentes. El ZIP original identifica la revisión 748e48b7383d16f0ee91eafb5d8ec54b7acbe37a, pero no incluye .git. Conservarlo como respaldo; no se ha creado commit ni publicación.

## Seguimiento

| ID | Problema anterior | Cambio y ubicación | Archivos | Propósito y resultado de implementación | Prueba/evidencia | Estado |
|---|---|---|---|---|---|---|
| M01 | Enlace a tarjeta sin detalle | Modal nativo en tarjetas de inicio, categorías y mapa | js/app.js, css/style.css | Consultar descripción, ubicación, fuente, recomendaciones y mapa; Escape y retorno de foco implementados | Sintaxis JS; captura pendiente | Parcial |
| M02 | Ubicación externa | Iframe OSM bajo demanda dentro de ficha y página de mapa, enlace Google Maps | js/app.js, mapa.html, css/style.css | Consulta del área general sin marcadores falsos; coordenadas individuales no verificadas | Conexión externa pendiente; captura pendiente | Parcial |
| M03 | Menú móvil mejorable | Menú hamburguesa hasta 900px, cierre, aria-expanded, controles de 44px | js/app.js, css/style.css | Mejorar navegación y adaptación | Prueba responsive pendiente | Parcial |
| M04 | Buscador solo filtra seis tarjetas por nombre | Filtra las 24 por nombre, texto, ubicación y categorías en ambos idiomas, normalización de tildes, contador, limpiar y estado vacío | js/app.js, js/data.js, css/style.css | Localizar experiencias sin recargar | Sintaxis aprobada; interacción pendiente | Parcial |
| M05 | Información limitada | Detalle organizado y consejos generales por categoría en español e inglés; conserva descripciones y fuentes originales | js/app.js | Consulta más clara; no añade datos turísticos específicos sin verificación | Revisión funcional pendiente | Parcial |
| M06 | Imágenes genéricas repetidas | Marcadores explícitos con nombre individual, icono de categoría y aviso de foto no disponible | js/app.js, css/style.css | Evitar fotografías atribuidas incorrectamente; faltan fotos auténticas | Captura pendiente | Parcial |
| M07 | Interacción y legibilidad | Foco visible, modal nativo, estados ARIA, contraste ajustado, reducción de movimiento | js/app.js, css/style.css | Facilitar interacción por teclado | Auditoría accesibilidad pendiente | Parcial |
| M08 | Sin retorno superior | Botón flotante tras 450 px, etiqueta bilingüe y movimiento reducido | js/app.js, css/style.css | Facilitar recorridos largos | Sintaxis aprobada; prueba interacción pendiente | Parcial |

## Pruebas
Consultar PRUEBAS_FASE5.txt. Validación sintáctica Node realizada. Chromium bloqueó navegación local HTTP y file:// por política del entorno. DNS externo no disponible. No hay mediciones Lighthouse ni capturas exitosas. No se afirma aprobación funcional.

## Recursos
Se conservan las referencias y créditos originales de Wikimedia Commons en js/data.js y creditos.html, sin verificar de nuevo autoría, licencia ni disponibilidad. Las tarjetas no presentan esas imágenes genéricas como fotografías específicas. Los marcadores son elementos CSS y texto originales, no fotografías. Cartografía: OpenStreetMap, https://www.openstreetmap.org/copyright; área general aproximada de Pitalito basada en la referencia del mapa original, sin marcador individual. Google Maps se conserva para consultar ubicaciones. Pendiente verificar las coordenadas de las 24 experiencias, fotografías auténticas, condiciones de acceso, fuentes originales, fechas y horarios.

## Rendimiento y accesibilidad
Carga del iframe por solicitud explícita; sin dependencia Leaflet en la página de mapa; controles con foco visible y preferencia de movimiento reducido. No se han medido resultados.

## Evidencias manuales después de abrir la versión local
Guardar en evidencias_fase5/despues/:
- M01_Fichas_detalladas.png: inicio, Ver experiencia de Nakama, 1440×900.
- M02_Mapa_integrado.png: dentro de ficha, Cargar mapa interactivo, esperar mapa real y mostrar aviso, 1440×900.
- M03_Navegacion_movil.png: 390×844, abrir menú hamburguesa.
- M04_Buscador.png: inicio, buscar CAFÉ y seleccionar categoría café, 1440×900.
- M05_Contenidos_ampliados.png: ficha Café La Meca, sección descripción y recomendaciones.
- M06_Marcadores_sin_fotografia.png: cuadrícula de tarjetas; evidencia de alternativa parcial, no fotografías individuales.
- M07_Accesibilidad_legibilidad.png: navegar con Tab y mostrar foco visible en tarjeta.
- M08_Regresar_inicio.png: desplazarse más de 450 px y mostrar botón flotante.
- EXTRA_Buscador_sin_resultados.png: buscar zzzzzz.
- EXTRA_Version_final.png: inicio completo.
Comprobar también 360, 390, 768, 1024 y 1440 px, cambio ES/EN, enlaces, consola, recursos 404, filtros, cierre modal por Escape, retorno de foco y botón superior. No incluir evidencias que no correspondan a una ejecución real.

## Publicación
En Windows, abrir una terminal en la carpeta extraída y ejecutar `python -m http.server 8000`; visitar http://localhost:8000. Para actualizar sin perder historial, usar el clon existente o clonar https://github.com/betasoul315/vive-pitalito1.git, revisar `git status` y `git branch --show-current`. Copiar los archivos modificados y nuevos a la raíz del clon (sin borrar otros archivos). Revisar `git diff` y confirmar pruebas. Si la rama activa es main y origin corresponde al repositorio, ejecutar:

```sh
git add js/app.js js/data.js css/style.css mapa.html INFORME_FASE_5.md PRUEBAS_FASE5.txt
git commit -m "feat: Vive Pitalito v1.0 - mejoras finales Fase 5 UNAD"
git push origin main
```

Añadir las evidencias reales si se desea. Verificar Settings > Pages y la URL https://betasoul315.github.io/vive-pitalito1/. No se ha verificado la configuración remota. No publicar hasta autorización y verificación local.

## Conclusión técnica
La candidata centraliza la exploración, incorpora navegación a detalles y búsqueda global, e identifica información pendiente. La aprobación final queda condicionada a la verificación funcional, cartográfica y fotográfica.
