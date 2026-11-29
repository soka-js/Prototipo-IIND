# Registro de cambios

Todo cambio al repositorio se anota aquí, el más reciente arriba. Es obligatorio (ver `CLAUDE.md`, sección 4).

## Formato de cada entrada

```
## AAAA-MM-DD · <autor> · rama <rama> · commit <hash corto>
- Qué cambió:
- Por qué:
- Archivos:
- Cómo se verificó: <salida real de pytest / backtest / CLI>
- Consultado con SOKA: sí (fecha y qué aprobó) / no aplica (cambio pequeño de la sección 2)
- Cifras nuevas y su origen: <de qué pestaña o cálculo sale cada una> / ninguna
- Modelo de Claude usado: <id del modelo>
```

---

## 2026-11-29 · Claude con SOKA · rama feat/claude-entrega-final · commit de esta entrada · Revisión para la entrega final
- Qué cambió:
  - `scripts/exportar_powerbi.py --check` y `test_export_is_reproducible` comparan los datos de `model.bim` descomprimidos. Al regenerar, `model.bim` no se reescribe si los datos son los mismos. Nueva función `iguales()` y una prueba que la cubre.
  - `docs/MODELOS.md`: el comentario «72 pruebas» (de octubre) pasa a «0 fallas», para que no vuelva a quedar viejo.
  - `powerbi/GUIA.md`: la nota decía que el proyecto no se había abierto en Power BI Desktop; se abrió el 2026-10-31.
- Por qué:
  - Al revisar los entregables finales en un computador nuevo (Python 3.13 con zlib-ng), `--check` y la prueba fallaban en `model.bim`.
  - Los datos eran idénticos: otra implementación de zlib comprime lo mismo con otros bytes. Le podía pasar igual a Lulo o a un compañero, sin que nada estuviera mal.
  - Los dos textos estaban desactualizados.
- Archivos: `scripts/exportar_powerbi.py`, `tests/test_powerbi.py`, `docs/MODELOS.md`, `powerbi/GUIA.md`, `CAMBIOS.md`. No cambia ningún archivo generado ni ninguna cifra.
- Cómo se verificó: antes del arreglo, en ese computador, `--check` decía «no coincide: ['Lulo_Impacto.SemanticModel/model.bim']». Al descomprimir las 10 tablas, los datos eran idénticos y el resto del archivo también. Salida real después:
    ```
    $ python -m pytest
    126 passed in 111.32s (0:01:51)
    $ python scripts/exportar_powerbi.py --check
    powerbi/ coincide (41 archivos)
    ```
- Consultado con SOKA: no aplica (corrección de un error y de documentación, sección 2). SOKA aprobó pasarlo a `main` el 2026-11-29 («Sí, pásalo tú»).
- Cifras nuevas y su origen: ninguna.
- Modelo de Claude usado: claude-opus-5-5

## 2026-10-31 · Claude con SOKA · rama feat/claude-dashboard-impacto · commit de esta entrada · E14: el dashboard en un enlace para el cliente (/dashboard)
- Qué cambió: el dashboard de impacto queda también en **https://prototipo-iind.vercel.app/dashboard**, como una página del prototipo. El cliente lo abre como el prototipo, en el navegador o el celular, sin Power BI y sin cargar datos.
  - Las mismas 3 páginas (Impacto · Qué y a quién · Bajo control), el mismo selector de escenario y las mismas cifras que el `.pbip`. Las cifras salen de `powerbi_vista.cifras()`, con las mismas definiciones que las medidas DAX; la página solo las dibuja.
  - La tipografía (Sora), los colores y el logo son los del prototipo, con la etiqueta «Prototipo académico · base sintética · resultados simulados», `noindex` y un botón «Ver el prototipo».
  - Interactivo: pestañas, escenario, detalle al pasar el mouse o tocar en cada gráfico. El enlace guarda la página y el escenario (`#pagina=valor&escenario=conservador`) para mandar uno concreto.
  - Se adapta al celular (probado en 390 px).
- Por qué: SOKA necesita compartir el prototipo y el dashboard con el cliente sin pedirle abrir Power BI. Se intentó publicarlo en Power BI en la web, pero Uniandes no permite iniciar sesión en Power BI con la cuenta de la universidad. SOKA eligió esta opción frente a Looker Studio o un PDF.
- Archivos:
  - `scripts/powerbi_web.py` (nuevo): genera la página.
  - `scripts/exportar_powerbi.py`: la escribe en `lulo_app/templates/dashboard.html`, y `--check` la verifica con el resto.
  - `lulo_app/main.py`: la ruta `/dashboard` sirve esa página, con `X-Robots-Tag: noindex`.
  - Pruebas en `tests/test_powerbi.py`: mismas cifras que Power BI y la ruta. En `tests/test_e2e.py`: computador y celular, cambio de escenario y de página, enlace con página y escenario, sin errores ni desplazamiento horizontal.
  - Documentación: `README.md`, `powerbi/GUIA.md`, `CLAUDE.md` y `CAMBIOS.md`.
  - No cambian `vercel.json` ni `api/index.py`: la función ya incluye `lulo_app/**` y la regla de Vercel manda todo a FastAPI.
- Cómo se verificó: Playwright en 1440 px y 390 px, en las 3 páginas y los 2 escenarios: sin errores de consola y sin desplazamiento horizontal. El detalle al pasar el mouse muestra la semana y las dos conversiones. Salida real:
    ```
    $ python -m pytest
    125 passed, 1 warning in 122.77s (0:02:02)
    $ python scripts/exportar_powerbi.py --check
    powerbi/ coincide (41 archivos)
    ```
- Consultado con SOKA: sí. El 2026-10-31 eligió «Link en Vercel». Es un cambio grande (agrega una página al prototipo desplegado): queda en línea cuando apruebe el pull request.
- Cifras nuevas y su origen: ninguna. Son las mismas del dashboard de Power BI. Los textos de apoyo, como «25,4 % con ofertas frente a 4,4 % sin ellas», salen de las mismas tablas (`indicadores`).
- Modelo de Claude usado: claude-opus-5-5

## 2026-10-31 · Claude con SOKA · rama feat/claude-dashboard-impacto · commit de esta entrada · E13: ajustes tras abrirlo en Power BI Desktop
- Qué cambió: se abrió `Lulo_Impacto.pbip` en Power BI Desktop (equipo de SOKA). Cargó las 3 páginas y las cifras coinciden con la vista previa, pero había cinco detalles que se corrigen en el generador:
  1. El intervalo usaba el separador decimal del modelo (es-CO, «+13,7») y las tarjetas el del equipo («+21.0»). Ahora `FORMAT(…, USERCULTURE())`: el mismo en las dos, se abra donde se abra. Se probó la función en Power BI Desktop antes de cambiarla.
  2. «$16K» en vez de $15.833: las tarjetas ahora muestran la cifra sin unidades automáticas (`labelDisplayUnits` = 1).
  3. Tres etiquetas cortadas pasan a «clientes con seguro gracias a las ofertas», «sin autorización: nunca contactados» y «laboratorio: más comisión que la regla», en 11 pt.
  4. El selector de escenario no se sincronizaba entre páginas: ahora tiene `syncGroup` y el escenario elegido se mantiene en las 3.
  5. Las barras y columnas iban en el orden del catálogo: ahora de mayor a menor, como en la vista previa. Las leyendas ya no muestran el título de la columna («grupo», «origen», «politica»).
- Por qué: SOKA pidió abrir el dashboard en su máquina antes de compartirlo con el cliente.
- Archivos: `scripts/powerbi_modelo.py`, `scripts/powerbi_vista.py` (las tres etiquetas), `powerbi/` (regenerado), `powerbi/GUIA.md`, `CAMBIOS.md`.
- Cómo se verificó: en Power BI Desktop, las 3 páginas en los dos escenarios después de «Actualizar» (la primera actualización dio un error pasajero de «referencia cíclica» en `origen` mientras el modelo se abría; la segunda cargó todo). Salida real:
    ```
    $ python -m pytest
    122 passed, 1 warning in 122.63s (0:02:02)
    $ python scripts/exportar_powerbi.py --check
    powerbi/ coincide (40 archivos)
    ```
- Consultado con SOKA: sí, son correcciones del mismo pedido del 2026-10-30. No cambia ninguna cifra.
- Cifras nuevas y su origen: ninguna.
- Modelo de Claude usado: claude-opus-5-5

## 2026-10-30 · Claude con SOKA · rama feat/claude-dashboard-impacto · commit de esta entrada · E13: dashboard de impacto de 3 páginas
- Qué cambió: el dashboard de Power BI de 8 páginas (E12) se reemplaza por el **dashboard de impacto de 3 páginas** que armó el equipo (`Lulo_Impacto_entrega.zip`): Impacto · Qué y a quién · Bajo control, con selector de escenario optimista / conservador.
  - **Igual que el del equipo:** las 3 páginas, sus visuales, colores y textos, y los datos dentro del modelo (no pide origen ni credenciales).
  - **Del de E12, porque es mejor para justificarlo:**
    - el **intervalo de 95 %** de la diferencia frente al grupo sin ofertas (+13,7 a +28,2 pp en el optimista; +7,9 a +22,1 pp en el conservador);
    - el **veredicto** «¿Las ofertas venden?», que lee ese intervalo;
    - el aviso de **muestra chica** con sus números (45 clientes sin ofertas, 2 compran);
    - el **exportador reproducible** con `--check` y pruebas, la vista previa web y las tablas de detalle de `powerbi/datos`, que no cambian ni un byte.
  - **Lo que se quita del dashboard del equipo y por qué:**
    - «×5,7 veces más conversión»: con 2 compras en el grupo sin ofertas, una compra más la baja a ×3,8. Lo reemplaza el intervalo.
    - La proyección con selector de 10.000 a 1.000.000 de clientes (100.000 por defecto): depende de un número supuesto. Queda «por cada 1.000 clientes contactados» ($15,8 M y $11,2 M), que es la comisión por cliente × 1.000.
    - La tabla `momento` (no la usaba ningún visual) y algunas filas de `control` que tampoco se usaban.
    - `datos_dashboard.xlsx`: las mismas tablas están en `powerbi/tablas` como CSV, que abren en Excel y sí se verifican byte a byte con `--check`.
  - **Correcciones de texto:** la nota decía «Ley 2300 (4 en 30 días)», pero el 4 es el tope de contactos de la base (`max_contactos_mes`), no de la ley; ahora dice «Tope de contactos de la base: 4 en 30 días por cliente; el push cuenta como contacto (Ley 2300)». La pestaña «Qué, a quién y cuándo» pasa a «Qué y a quién», porque ningún visual muestra el cuándo. La tarjeta «84 · nunca se contacta a quien no autorizó» pasa a «sin autorización: nunca contactados».
  - **Una sola vista previa** (`powerbi/vista_previa.html`) con el selector de escenario, en lugar de dos archivos. Se ajusta al ancho de la pantalla, también en el celular.
  - Las medidas DAX se reescribieron sin las variables repetidas que no se usaban: cada una lee los seis conteos del piloto y dice qué es.
- Por qué: pedido de SOKA el 2026-10-30: «el que quedó en GitHub está muy complejo… solo cambia el dashboard; si ves que hay cosas que el otro tenga que estén mejor, déjalas así, pero la idea es encontrar un punto medio de nivel que sea comprensible para nosotros justificarlo».
- Archivos:
  - `scripts/powerbi_modelo.py` (reescrito): `agregar()` arma las 10 tablas del dashboard desde `powerbi/datos`; el proyecto `Lulo_Impacto.pbip` lleva los datos dentro del modelo; 32 medidas, 3 páginas y el tema `tema-lulo-impacto.json`. Los subtítulos y notas al pie con cifras se escriben con los mismos datos.
  - `scripts/powerbi_vista.py` (reescrito).
  - `scripts/exportar_powerbi.py`: arma el dashboard nuevo y borra lo que ya no se genera (el proyecto `Lulo.pbip` anterior), sin tocar `GUIA.md`, `casos.csv`, la caché de Power BI ni un `.pbix` guardado.
  - `powerbi/`: sale `Lulo.pbip` con sus carpetas y `tema-lulo.json`; entran `Lulo_Impacto.pbip`, `tablas/` y `tema-lulo-impacto.json`; cambian `medidas.dax`, `vista_previa.html` y `GUIA.md` (reescrita: cómo defender cada cifra). `powerbi/datos/` no cambia.
  - `tests/test_powerbi.py` (17 pruebas), `docs/CASOS.md` (las lecciones apuntan a las páginas nuevas), `README.md`, `CLAUDE.md`, `CAMBIOS.md`, `.gitignore` (`powerbi/*.pbix`).
- Cómo se verificó:
  - Antes de cambiar nada, cada tabla del zip del equipo se recalculó desde `powerbi/datos` de `main` (`indicadores`, `curva`, `ramo`, `segmento`, `momento`, `origen`, `control`, `reglas`, `laboratorio` y `laboratorio_resumen`): **0 diferencias**.
  - `tests/test_powerbi.py` recuenta cada número de las tablas del dashboard desde el detalle por otro camino, compara la diferencia y el intervalo de la vista previa con los de `exportar_powerbi.lectura()` y verifica que los datos dentro del modelo sean los mismos de `powerbi/tablas`.
  - La vista previa se probó con Playwright en 1320 px y 390 px, en los dos escenarios: sin errores de consola y sin desplazamiento horizontal.
  - Salida real:
    ```
    $ python -m pytest
    122 passed, 1 warning in 133.91s (0:02:13)
    $ python scripts/exportar_powerbi.py --check
    powerbi/ coincide (40 archivos)
    ```
    Antes del cambio, `main` daba 119 passed; salen las 14 pruebas del dashboard anterior y entran 17.
- Consultado con SOKA: sí. Lo pidió él el 2026-10-30 («haz eso y ya, solo cambia el dashboard»). Pasa a `main` solo con su aprobación del pull request.
- Cifras nuevas y su origen: ninguna nueva. El intervalo de 95 % y el veredicto ya estaban en E12 (`exportar_powerbi.lectura()`); «por cada 1.000 clientes contactados» = comisión por cliente contactado ($15.833 y $11.245, de `piloto_clientes`) × 1.000; «1 de 46, el 2 %» sale de `dim_cliente` (segmento «Con mascota» y `seguros_lulo`); «4 en 30 días» de `dim_cliente[max_contactos_mes]`.
- Modelo de Claude usado: claude-opus-5-5

## 2026-10-22 · Claude con SOKA · rama feat/claude-powerbi · commit de esta entrada · E12: dashboard de resultados en Power BI y casos reales
- Qué cambió: un dashboard de 8 páginas para responder si el motor convierte ofertas en ventas. Como la base no trae respuestas a ofertas, separa tres tipos de datos y los marca:
  - la base del reto;
  - lo que decide el motor;
  - un piloto simulado.
  - **`scripts/exportar_powerbi.py`** (nuevo) escribe `powerbi/datos/` en estrella: 21 tablas en CSV.
    - **Base:** campañas previas, pólizas por mes, pagos a otras aseguradoras, clientes y ramos.
    - **Motor:** plan al corte con alcance y ventas esperadas, backtest e invariantes.
    - **Piloto simulado:** el año de la base recorrido semana a semana (36 evaluaciones de los 600 clientes) con el motor de verdad, su grupo de control, su política de contacto y lo que aprende de cada cliente. Solo las respuestas son inventadas:
      - si el cliente ve la oferta, con el alcance que calcula el motor (M3 o el banner);
      - si la acepta, con la verdad del laboratorio en dos mundos («señal» y «regla correcta»);
      - las compras por su cuenta, sin oferta y en los dos grupos, al ritmo de Pagos_Seguros.

      Los sorteos son comunes a los dos mundos y el control queda idéntico. Tiene el formato de `docs/DATOS_REALES.md`: con el piloto real se cambian tres archivos.
    - **Laboratorio:** series, calibración, pesos aprendidos, τ y resumen de `laboratorio.json`.
    - **Casos y meta:** los casos reales, y las versiones, la semilla y el hash de la base.
    - `--check` verifica todo `powerbi/`.
  - **`scripts/powerbi_modelo.py`** (nuevo) genera el proyecto **`powerbi/Lulo.pbip`**:
    - el modelo semántico con tipos tomados de los CSV, carga con cultura en-US y el parámetro «Origen», que apunta a GitHub o a una carpeta local;
    - 23 relaciones;
    - 88 medidas DAX, también en `powerbi/medidas.dax`: diferencia frente al control con IC 95 %, valor p, ventas y comisión incrementales, efecto mínimo detectable, veredicto, calibración, motor frente a regla, embudo, plan, base y laboratorio;
    - 8 páginas con 75 visuales y el tema Lulo (`tema-lulo.json`).

    Las series pasan el validador de la guía de visualización en modo oscuro. La lima `#E8FF00` queda como acento, no como serie.
  - **`scripts/powerbi_vista.py`** (nuevo) genera `powerbi/vista_previa.html`: las mismas 8 páginas en el navegador, sin Power BI. Calcula cada cifra con la misma definición que la medida DAX y sirve para revisar las medidas.
  - **`powerbi/casos.csv` y `docs/CASOS.md`** (nuevos): 20 casos reales de empresas con métodos como los del prototipo, con fuente y nivel de confianza (15 alta, 5 media). Son 7 éxitos, 1 sin efecto, 6 mixtos y 6 fracasos, con 6 lecciones conectadas con el prototipo y el dashboard. Quedan fuera las cifras que no se pudieron confirmar.
  - **`powerbi/GUIA.md`** (nueva): cómo abrirlo, qué es real y qué es simulado, el resultado de los dos mundos y los supuestos. También cada página con sus campos, cómo pasar al piloto real sin subir datos al repo y un plan B para armarlo a mano.
  - **Pruebas:** `tests/test_powerbi.py` (nuevo, 14 pruebas) cubre:
    - **Reproducibilidad:** el exportador da byte a byte lo que está en `powerbi/`.
    - **Coherencia del piloto con el motor:**
      - el grupo sale del hash;
      - el control nunca ve ofertas y queda idéntico en los dos mundos;
      - cada venta por oferta es una aceptación;
      - las compras cuentan desde la primera decisión;
      - el formato es el de datos reales.
    - **Medidas:** las dos cuentas independientes de la diferencia coinciden.
    - **Modelo e informe:**
      - el modelo calza con los CSV y todas las referencias DAX existen, sin `CALCULATE` en filtros booleanos;
      - los campos del informe existen;
      - la etiqueta del prototipo está en cada página;
      - no hay columnas de nombres de comercios.
    - **Casos:** cada caso tiene fuente.
  - **Otros archivos:** `README.md`, `CLAUDE.md` (E12, invariante del dashboard, comandos y mapa) y `.gitignore` (caché local de Power BI).
- Por qué: el equipo pidió, tras su reunión, un dashboard de Power BI «de alto impacto» con estadísticas para saber si el modelo convierte los seguros ofrecidos en ventas. También pidieron referenciar casos reales de éxito o fracaso de empresas con métodos parecidos. La propuesta, con los tres tipos de datos, el piloto simulado marcado como tal y estos entregables, la aprobó SOKA el 2026-10-22.
- Archivos: `scripts/exportar_powerbi.py`, `scripts/powerbi_modelo.py`, `scripts/powerbi_vista.py`, `powerbi/` (todo), `docs/CASOS.md`, `tests/test_powerbi.py`, `README.md`, `CLAUDE.md`, `CAMBIOS.md`, `.gitignore`. No cambian el motor, las reglas, la base, los modelos ni la app.
- Cómo se verificó:
  - `python -m pytest` → 119 passed, 1 warning in 117.12s: las 105 de antes, con las 6 de punta a punta, más las 14 nuevas.
  - `python scripts/exportar_powerbi.py --check` → «powerbi/ coincide (30 archivos)». Da lo mismo con el Python del sistema y con el del `.venv`.
  - Invariantes: 0 violaciones.
  - La vista previa se probó con Playwright en las 8 páginas, en 1440 × 900 y 390 × 844: sin errores de consola y sin desplazamiento horizontal.
  - El proyecto `.pbip` **no se pudo abrir en Power BI Desktop**, porque el entorno es Linux. La guía trae el plan B y la vista previa para comparar cifras.
- Consultado con SOKA: sí, el 2026-10-22. Aprobó el plan («ok si estoy de acuerdo con tu propuesta», con el pedido de los casos reales) y después pasarlo a `main` («Listo pasa a main todo lo q acabamos de hacer»).
- Cifras nuevas y su origen:
  - **Piloto simulado** (salida del exportador):
    - **«señal»:** 437 clientes en tratamiento y 45 en control; compran 25,4 % frente a 4,4 %; diferencia +21,0 pp (IC 95 % +13,7 a +28,2; p = 0,0016); 92 clientes compran por las ofertas; comisión incremental $6.919.020; 968 ofertas vistas y 99 aceptadas (10,2 %); observado / esperado 1,42.
    - **«regla correcta»:** 19,5 % frente a 4,4 %; +15,0 pp (+7,9 a +22,1; p = 0,0127); 66 clientes; $4.913.935; 70 aceptadas de 987 (7,1 %); 0,98.
    - **En los dos mundos:** el motor elige lo mismo que la regla en el 99,6 %, porque en el piloto el motor de la población no se reentrena; el efecto mínimo detectable es de unos 17 a 19 pp.
  - **Compras por su cuenta:** pares cliente-ramo de Pagos_Seguros (SOAT 50, Vida 27, Hogar 24, Mascotas 12) sobre 600 clientes × 48,7 semanas.
  - **Plan al corte:** 219 push, 183 banner, 40 en control, 84 sin autorización y 74 sin nada que ofrecer.
  - **Base:** 7.193 pólizas emitidas en el año, $129.194.121 de comisión de primas emitidas, $20.668.000 pagados a otras aseguradoras y conversión de las campañas de 10,5 %. Salen de las pestañas de la base.
  - **Casos:** cada cifra lleva su fuente en `powerbi/casos.csv`.
- Modelo de Claude usado: claude-opus-5-5.

## 2026-10-21 · Claude con SOKA · rama feat/claude-solo-app → main · SOKA elige la versión A (solo la app)
- Qué cambió:
  - SOKA comparó las dos alternativas de E11 y eligió A, solo la app con el recorrido automático como video, para pasar a `main`.
  - `README.md`: la tabla de versiones dice que producción es A. B (`feat/claude-consola-lulo`, app + consola de Lulo) queda como alternativa que no se eligió, con su enlace de vista previa.
  - `CLAUDE.md`: E11 queda como hecha y en `main`; la consola no se eligió y agregarla después es un cambio grande.
  - Sin cambios de código.
- Por qué: SOKA pidió pasar a `main` lo que se venía probando y, preguntado por cuál de las dos, eligió «A · Solo la app».
- Archivos: `README.md`, `CLAUDE.md`, `CAMBIOS.md`.
- Cómo se verificó: sobre esta rama, `python -m pytest` → 105 passed (incluye las 6 de punta a punta); `train_motor.py --check`, `laboratorio.py --check` y `train_models.py --check` coinciden; backtest con 0 violaciones.
- Consultado con SOKA: sí, el 2026-10-21: «pasa eso a main», versión A.
- Cifras nuevas y su origen: ninguna.
- Modelo de Claude usado: claude-opus-5-5.

## 2026-10-21 · Claude con SOKA · rama feat/claude-solo-app (y luego feat/claude-consola-lulo) · commit de esta entrada · recorrido automático como video
- Qué cambió: el recorrido automático es ahora una «película» del prototipo, que se explica solo (`public/static/v3/film.js`). Reemplaza la versión de la entrada anterior (tarjeta que avanzaba sola); el recorrido paso a paso no cambia.
  - **Cursor:** se mueve por la pantalla y hace los clics de verdad en la app, con un efecto de toque: avisos, pago del SOAT, la transferencia a Laura (+, Transferir, contacto, monto, confirmar), la notificación, «Activar», las pestañas y Tu año.
  - **Subtítulos:** abajo cuentan lo que pasa, con las cifras del motor: días al vencimiento, P(acepta), el paso del momento, valor esperado, apetito antes y después, resultado del laboratorio y tamaño del piloto.
  - **Globos:** junto a cada cosa nueva, unidos al elemento con una línea; usan los textos de lo nuevo de `content.js`.
  - **Capítulos:** son los mismos 11 del recorrido paso a paso. El escritorio deja solo el teléfono, achicado para que quepan los subtítulos. La etiqueta «Prototipo académico · datos simulados» sigue a la vista; en el celular va debajo de los subtítulos.
  - **Controles de video:** pausar y seguir (barra, espacio o tocar la pantalla), capítulo anterior o siguiente (← →), saltar a cualquier capítulo (prepara el estado que necesita), voz opcional con la síntesis del navegador (apagada por defecto), «Paso a paso» (pasa al recorrido manual en el mismo capítulo) y Salir (Esc). Al final ofrece ver de nuevo, explorar o escenarios.
  - **Desde el recorrido manual:** cada tarjeta tiene «Verlo en automático desde aquí».
  - **Otros:** `tour.js` vuelve a ser solo el recorrido paso a paso; la notificación no se esconde mientras corre la película; `?ritmo=` sigue sirviendo para acelerar o frenar.
- Por qué: SOKA pidió que el recorrido automático fuera «más tipo video animado», con el cursor a la vista y la explicación integrada en la app, «como si fuera el propio prototipo autoexplicándose», solo para la parte automática.
- Archivos: `public/static/v3/film.js` (nuevo), `public/static/v3/tour.js`, `public/static/v3/app.js`, `public/static/v3/app.css`, `lulo_app/templates/app.html`, `tests/test_e2e.py`, `README.md`, `CLAUDE.md`, `CAMBIOS.md`.
- Cómo se verificó:
  - `python -m pytest` → 105 passed.
  - La prueba de punta a punta `test_automatic_tour_is_the_prototype_explaining_itself` comprueba la pausa, el final solo con los 11 capítulos, Vida aceptada en el CSV por los clics del cursor y el paso de manual a película y de vuelta. Estable en 3 corridas.
  - Con Playwright, la película completa duró 218 s (3 min 38 s) a ritmo normal y 78 s a `?ritmo=0.35` en escritorio (1440 × 900), y 81 s a `?ritmo=0.35` en celular (390 × 844), sin errores de consola.
  - Los controles (pausa, siguiente, salto al capítulo 5, «Paso a paso», «Verlo en automático desde aquí» y Esc) funcionan.
  - Se corrigió un error encontrado al probar: la capa que bloquea los clics seguía activa después de salir.
- Consultado con SOKA: sí, el 2026-10-21 (su pedido).
- Cifras nuevas y su origen: las de los subtítulos salen del motor en vivo (evaluación y registro de la sesión), de `laboratorio.json` y de `modelos.json`; las duraciones, de la medición con Playwright.
- Modelo de Claude usado: claude-opus-5-5.

## 2026-10-21 · Claude con SOKA · rama feat/claude-solo-app (y luego feat/claude-consola-lulo) · commit de esta entrada · recorrido automático
- Qué cambió: el recorrido guiado tiene una opción automática. Se reproduce solo: lee cada paso, lo hace en el teléfono (lo que antes era «Hazlo por mí») y sigue, sin que nadie toque nada.
  - **Tiempo de lectura:** unos 35 ms por carácter del texto, entre 5,5 y 15 s por paso; el recorrido completo dura unos 3 minutos. Una barra lima muestra cuánto falta para seguir.
  - **Controles:** «Pausar», «Seguir» y «Paso a paso» (vuelve al modo manual). En el paso de Tu año, además, pasa tres capítulos de la historia.
  - **Dónde se activa:** en el encabezado («Recorrido automático»), en la bienvenida (cuarta opción) y desde la tarjeta del recorrido («Que se reproduzca solo»).
  - **Ritmo:** `?ritmo=` lo acelera o lo hace más lento (de 0,05 a 3).
  - **Pistas:** en automático la pista dice si sigue solo, si está haciendo el paso o si está en pausa, en vez de «toca…».
  - **Íconos:** los de reproducir y pausar son SVG, porque los símbolos ⏵ y ⏸ no se ven con la fuente de la app.
- Por qué: a SOKA le gusta que haya un botón que haga el recorrido paso a paso de forma automática, sin que el cliente tenga que tocar nada, como opción.
- Archivos: `public/static/v3/tour.js`, `public/static/v3/app.js`, `public/static/v3/app.css`, `lulo_app/templates/app.html`, `tests/test_e2e.py`, `README.md`, `CLAUDE.md`, `CAMBIOS.md`.
- Cómo se verificó:
  - `python -m pytest` → todo pasa, con la prueba nueva `test_automatic_tour_plays_by_itself_and_can_pause`: en pausa no avanza, al seguir llega solo al final y el CSV trae Vida aceptada. Las 6 pruebas de punta a punta son estables en 3 corridas.
  - Con Playwright, el recorrido automático completo a ritmo normal duró 2 min 39 s desde el paso 2 (unos 2 min 50 s en total) y a `?ritmo=0.1`, 29 s. En el celular, la tarjeta dentro del teléfono muestra «Pausar». Sin errores de consola.
- Consultado con SOKA: sí, el 2026-10-21 (su pedido).
- Cifras nuevas y su origen: la duración del recorrido, medida con Playwright como dice arriba.
- Modelo de Claude usado: claude-opus-5-5.

## 2026-10-21 · Claude con SOKA · rama feat/claude-solo-app · commits bc82492, 102f17e, e9e3875, a58302e y el de esta entrada · E11 (reglas v2.1)
- Qué cambió:
  - (0) A pedido de SOKA («push de todo»), merge de soka-js/Prototipo-IIND#3 (accesibilidad) a `main` (dd5a95b) con el Preview de Vercel en `success`. Esta rama parte de ese `main`.
  - (1) **Backtest y plan más rápidos con las mismas decisiones** (bc82492). `evaluate(..., lite=True)` no arma la traza. Las previas por defecto se calculan una vez por nombre y `puntuar` reutiliza la varianza.
  - (2) **Reglas v2.1** (102f17e).
    - Con respuestas, la dispersión del apetito entre clientes (τ) se estima con Bayes empírico (`bayes.ApetitoEB`, verosimilitud marginal en una rejilla fija) y la previa se cambia sin volver a correr las respuestas (`Creencias.cambiar_previa`).
    - `train_motor.py --respuestas` la usa en el retador, la guarda si se promueve y la muestra en el reporte.
    - Sin respuestas sigue en 0,25. `motor-1.0` se conserva porque su versión es la semilla del sorteo de exploración.
    - Laboratorio `lab-1.1`: reestima τ cada 5 rondas y tiene el escenario nuevo «dato nuevo», una columna que la base no trae, comparado con el mismo motor sin ella.
  - (3) **Solo la app** (e9e3875). Se quitan el panel de la derecha (nueve pestañas), «Estás viendo» y la tarjeta de decisión, con su código y 209 reglas de CSS que solo usaban ellos. Quedan:
    - un encabezado con el recorrido, los escenarios, «Resaltar lo nuevo», «¿Qué es este prototipo?», el cambio de personaje y «Descargar respuestas (CSV)»;
    - una guía al lado del teléfono que aparece solo con el recorrido o los escenarios (en el celular, una hoja desde «Guía»);
    - escenarios que dicen qué decidió el motor y por qué;
    - el CSV de respuestas en el formato de `docs/DATOS_REALES.md`;
    - la cola de ofertas, que pasa sola al cerrarse una ventana;
    - la descripción de lo nuevo al pasar el mouse.
  - (4) **Pruebas de punta a punta** con Playwright (a58302e): `tests/test_e2e.py` y `playwright==1.56.0` en `requirements-dev.txt`. La tarjeta del recorrido marca `aria-busy`.
  - (5) Documentación:
    - `docs/RESUMEN.md`, el resumen de una página para la entrega;
    - `docs/MOTOR.md`: v2.1, laboratorio actualizado, «dato nuevo» y Bayes empírico;
    - `docs/DATOS_REALES.md`: el CSV del prototipo y τ̂ en el reporte;
    - `README.md` y `CLAUDE.md`: v2.1, E11, invariantes y mapa del código;
    - corrección de redondeo: el intervalo de Hogar es de 5,1 % a 17,6 % (0,051455 en `motor.json`), no de 5,2 %.
- Por qué: SOKA aprobó todas las mejoras propuestas después de E10 («estoy de acuerdo con todo»). Pidió quitar el panel de explicación porque «no sirve» y confundía: «dejar solo la app». Pidió también, en otra rama, una versión igual con un panel de más valor (`feat/claude-consola-lulo`), para revisar las dos al final y decidir cuál pasa a `main`.
- Archivos: `lulo_app/core/engine.py`, `lulo_app/core/backtest.py`, `lulo_app/core/rules.py`, `lulo_app/core/__main__.py`, `lulo_app/ml/bayes.py`, `lulo_app/ml/motor.py`, `lulo_app/ml/motor.json`, `lulo_app/ml/laboratorio.json`, `scripts/train_motor.py`, `scripts/laboratorio.py`, `lulo_app/templates/app.html`, `public/static/v3/` (`app.js`, `app.css`, `tour.js`, `aprende.js`, `content.js`), `tests/test_core.py`, `tests/test_motor.py`, `tests/test_api_v3.py`, `tests/test_ml.py`, `tests/test_e2e.py`, `requirements-dev.txt`, `docs/RESUMEN.md`, `docs/MOTOR.md`, `docs/DATOS_REALES.md`, `README.md`, `CLAUDE.md`, `CAMBIOS.md`.
- Cómo se verificó:
  - `python -m pytest` → 104 passed, incluidas 5 de punta a punta (estables en 4 corridas de unos 16 s).
  - `python -m lulo_app.core backtest` → violaciones de las invariantes: 0; máximo de 4 push en 30 días.
  - `train_motor.py --check`, `laboratorio.py --check` y `train_models.py --check` → coinciden.
  - Contra una línea base guardada antes del cambio, la salida es idéntica en el backtest cada 14 días, en el plan de los 600 (al corte, a +30 días y con la regla v1.3) y en 40 evaluaciones completas. Tras v2.1, las filas y el resumen del plan también son idénticos; solo cambia la etiqueta `rules_version`.
  - En el navegador (Playwright, 1440 × 900 y 390 × 844): recorrido completo, escenarios, descarga del CSV y hoja del celular, sin errores de consola y sin desborde horizontal.
- Consultado con SOKA: sí, el 2026-10-21. Aprobó todas las mejoras y quitar el panel; la versión con consola va aparte, para que él elija.
- Cifras nuevas y su origen:
  - **Tiempos** (local, `time.perf_counter`): backtest de 10,7 s a 6,3 s y plan de 0,68 s a 0,39 s.
  - **Laboratorio** (`lulo_app/ml/laboratorio.json`):
    - +10,2 %, −1,0 %, +10,4 %, +10,5 % y +9,0 % frente a la regla;
    - «dato nuevo» +0,8 % frente al motor sin la columna, con pesos 0,13 y 0,16 (verdad 0,10 y 0,30);
    - τ̂ 0 («regla correcta») y 0,14 («señal», verdad 0,20);
    - error de calibración final de 2,14 a 1,75 puntos.
  - **`docs/RESUMEN.md`**: `motor.json`, `python -m lulo_app.core campana`, `python -m lulo_app.core backtest` y `modelos.json`, como dice su pie.
- Modelo de Claude usado: claude-opus-5-5.

## 2026-10-21 · Claude con SOKA · rama feat/claude-readme-versiones · commit de esta entrada · enlaces para comparar versiones
- Qué cambió: `README.md` abre con la tabla «Versiones en revisión antes de pasar a `main`». Tiene el enlace de producción y las vistas previas de Vercel de las dos alternativas de E11: A (`feat/claude-solo-app`, solo la app) y B (`feat/claude-consola-lulo`, app + consola de Lulo). Sin cambios de código.
- Por qué: SOKA pidió dejar en el README el enlace de `main` y el de las versiones que se están probando, para que él y el equipo comparen las dos antes de decidir cuál pasa a `main`.
- Archivos: `README.md`, `CAMBIOS.md`.
- Cómo se verificó: las URL siguen el formato de alias por rama que el bot de Vercel publicó en soka-js/Prototipo-IIND#2: `prototipo-iind-git-<rama con «/» cambiado por «-»>-proyects-soka.vercel.app`. Desde este entorno no se puede abrir vercel.app.
- Consultado con SOKA: sí, el 2026-10-21 (es su pedido); solo documentación.
- Cifras nuevas y su origen: ninguna.
- Modelo de Claude usado: claude-opus-5-5.

## 2026-10-21 · Claude con SOKA · rama claude/admiring-wozniak-xaengq · commit ac3aac4 · accesibilidad del panel
- Qué cambió:
  - El buscador y las listas de filtros de la pestaña «Cliente» (`#xq`, `#xout`, `#xramo` y `#xsrc`) tienen ahora `aria-label`.
  - En el celular, el botón flotante «Panel» se oculta mientras está abierta la bienvenida, como ya pasaba durante el recorrido.
  - Prueba nueva `test_page_form_controls_have_accessible_names`.
- Por qué: E10 ya estaba en `main` (soka-js/Prototipo-IIND#2, merge d9efcbb). Una auditoría con Playwright en escritorio y celular encontró dos cosas. Los cuatro filtros no tenían nombre para lectores de pantalla. El botón «Panel» se veía detrás del diálogo de bienvenida.
- Archivos: `lulo_app/templates/app.html`, `public/static/v3/app.css`, `tests/test_motor.py`, `CAMBIOS.md`.
- Cómo se verificó:
  - `python -m pytest` → 94 passed.
  - Sin el cambio en `app.html`, la prueba nueva falla y lista los cuatro campos.
  - Con Playwright a 390 × 844: el botón tiene `display: none` con la bienvenida abierta y `block` después; sin errores de consola.
  - La auditoría recorrió las 9 pestañas del panel y Home, Tu año y Protección en escritorio: sin errores de consola y sin desborde horizontal.
- Consultado con SOKA: no aplica (accesibilidad y ajuste visual, sección 2).
- Cifras nuevas y su origen: ninguna.
- Modelo de Claude usado: claude-opus-5-5.

## 2026-10-21 · Claude con SOKA · rama claude/admiring-wozniak-xaengq → main · aprobación de E10 (reglas v2.0)
- Qué cambió: SOKA aprobó completa la etapa E10 (motor bayesiano, laboratorio, camino para datos reales y experiencia guiada) y pidió pasarla a `main`. `CLAUDE.md` mueve lo que estaba «pendiente de confirmar» a las decisiones aprobadas (reglas v2.0) y marca E10 como hecha. Sin cambios de código.
- Por qué: queda registrada la aprobación antes del merge, como pide `CLAUDE.md` (sección 3).
- Archivos: `CLAUDE.md`, `CAMBIOS.md`.
- Cómo se verificó (sobre 8b221c3, antes del merge):
  - `python -m pytest` → 93 passed.
  - `python -m lulo_app.core backtest` → 0 violaciones; máximo de 4 push en 30 días.
  - `python scripts/train_motor.py --check`, `python scripts/laboratorio.py --check` y `python scripts/train_models.py --check` → coinciden.
- Consultado con SOKA: sí, el 2026-10-21: «todo aprobado, pásalo a main».
- Cifras nuevas y su origen: ninguna.
- Modelo de Claude usado: claude-opus-5-5.

## 2026-10-21 · Claude con SOKA · rama claude/admiring-wozniak-xaengq · commits 527da5e, ac41307 y 3cbeb29 · reglas v2.0
- Qué cambió:
  - (0) A pedido de SOKA se creó y se hizo merge del pull request soka-js/Prototipo-IIND#1 (`feat/equipo-modelos-v1.3` → `main`, commit d9c95e6) con 72 passed, backtest con 0 violaciones, `--check` y el Preview de Vercel en `success`.
  - (1) **Motor bayesiano (reglas v2.0).** El valor esperado pasa a ser P(acepta | ve) × comisión a 12 meses. P sale de una regresión probit bayesiana con actualización en línea (`lulo_app/ml/bayes.py`, `lulo_app/ml/motor.py`). Sus creencias previas vienen de la base: la conversión de cada ramo, con un Beta-Binomial jerárquico con Bayes completo sobre Campanas_Previas; el efecto del momento (el evento pasó hace menos de 30 días), con una serie de casos autocontrolada sobre las 113 compras externas de Pagos_Seguros, jerárquica por ramo y con la exposición medida para no inflar el promedio; y la señal media (× 0,6 con duda). 38 rasgos se descubren de los datos (`lulo_app/ml/rasgos.py`), empiezan con peso 0 y la duda total se reparte entre todos (0,45/√D). El motor aprende el apetito del cliente con las respuestas de la sesión y explora con muestreo de Thompson en el 10 % del tratamiento (buckets 10 a 19; el control no cambia). Las compuertas de v1.3 no cambian. `MOTOR = "regla"` (o `Context.motor`) reproduce v1.3, y cada evaluación dice qué habría elegido la regla.
  - (2) `scripts/train_motor.py` escribe `lulo_app/ml/motor.json` en Python puro y de forma determinista. Tiene `--check`, `--respuestas` (aprende de respuestas reales y solo promueve con campeón/retador), `--datos`, `--salida`, `--reporte` y `--sin-clientes`.
  - (3) `scripts/laboratorio.py` escribe `lulo_app/ml/laboratorio.json`: verdad simulada, 4 escenarios y 5 políticas.
  - (4) Camino para datos reales: `LULO_DATASET` en `core/store.py` y `core/catalog.py`, y `scripts/validar_datos.py`. El catálogo acepta valores mensuales que cambian (promedio ponderado por pólizas) y varias campañas por ramo (columna opcional `ramo`). `train_models.py` lee Seguros_Mensual de `LULO_DATASET`.
  - (5) CLI `explicar` y `motor`, `campana --motor`, ruta `GET /api/v3/motor` y columnas nuevas en el plan (`p`, `ev_regla`, `ramo_regla`, `policy`).
  - (6) **Experiencia guiada** en la v3: bienvenida con qué es el prototipo, las cuatro cosas nuevas y tres caminos; recorrido de 11 pasos con Sebastián (`public/static/v3/tour.js`); «Resaltar lo nuevo» (`data-new` en las pantallas) y su lista en «Estás viendo»; «Lo que acaba de decidir el motor» debajo del teléfono; pestañas «Recorrido» y «Aprendizaje» (`public/static/v3/aprende.js`, con gráficos accesibles y tabla equivalente); P(acepta) en la tabla de candidatos. En el celular, el recorrido va como tarjeta dentro del teléfono.
  - (7) Corrige «Laura M..» (punto doble) en «Por qué lo ves» y en el comprobante.
  - (8) `docs/MOTOR.md` y `docs/DATOS_REALES.md` nuevos; `README.md` y `CLAUDE.md` (invariante del motor, etapa E10, lo pendiente de aprobar) actualizados.
- Por qué: SOKA pidió, después de hablar con Lulo, dos cosas. Primero, un motor con lógica real de machine learning o probabilidad que use los datos, funcione igual o mejor con más datos y más tipos de datos, y esté explicado para que el equipo lo estudie y lo justifique. Segundo, un prototipo que se entienda al abrirlo: el contacto de Lulo dijo que no sabía qué hacer ni qué era nuevo.
- Archivos: `lulo_app/ml/bayes.py`, `lulo_app/ml/rasgos.py`, `lulo_app/ml/motor.py`, `lulo_app/ml/motor.json`, `lulo_app/ml/laboratorio.json`, `lulo_app/core/engine.py`, `lulo_app/core/experiment.py`, `lulo_app/core/rules.py`, `lulo_app/core/__main__.py`, `lulo_app/core/store.py`, `lulo_app/core/catalog.py`, `lulo_app/api_v3.py`, `scripts/train_motor.py`, `scripts/laboratorio.py`, `scripts/validar_datos.py`, `scripts/train_models.py`, `lulo_app/templates/app.html`, `public/static/v3/` (`app.js`, `screens.js`, `content.js`, `app.css`, `tour.js`, `aprende.js`), `tests/test_motor.py`, `tests/test_api_v3.py`, `tests/test_ml.py`, `docs/MOTOR.md`, `docs/DATOS_REALES.md`, `README.md`, `CLAUDE.md`, `CAMBIOS.md`.
- Cómo se verificó:
  - `python -m pytest` → 93 passed (21 pruebas nuevas en `tests/test_motor.py`).
  - `python -m lulo_app.core backtest` → 0 violaciones; máximo de 4 push en 30 días.
  - `python scripts/train_motor.py --check`, `python scripts/laboratorio.py --check` y `python scripts/train_models.py --check` → coinciden. Dos entrenamientos seguidos dieron el mismo sha256.
  - Plan de campaña al corte: mismos resultados y canales que v1.3 (219 push, 183 banner, 84 sin autorización, 74 sin oferta, 40 de control). De 442 decisiones, 403 iguales y 39 cambian (9 de clientes que exploran).
  - El camino de datos reales probado con una copia de la base fuera del repositorio: validar, escribir el manifiesto, entrenar con `--datos` y obtener el mismo embudo y el mismo momento.
  - Recorrido completo en Playwright, en escritorio (1440×900) y en celular (390×844); también exploración libre, escenarios rápidos, pestañas «Aprendizaje» y «Motor» y `/v2`: sin errores de consola. Sin cambios en `/v2`, en `vercel.json`, en `api/` ni en `requirements*.txt`.
- Consultado con SOKA: sí. El 2026-10-21 pidió en la conversación implementarlo en una rama aparte, completo y sin consultas intermedias. Queda para su revisión antes de pasar a `main`; en `CLAUDE.md` se lista lo que debe confirmar: valor esperado v2.0, Hogar con la predictiva, traslado del efecto del momento, 10 % de exploración y previas.
- Cifras nuevas y su origen:
  - De `scripts/train_motor.py` sobre la base (`motor.json`):
    - Conversión encogida: SOAT 12,5 %, Vida 9,5 %, Desempleo 8,6 %, Hogar 10,7 % (de 5,2 % a 17,6 %), Mascotas 10,5 % y Viajes 10,2 %. Interés 30,8 %, cierre 33,7 % y alcance del banner 25,4 % (Campanas_Previas).
    - Momento: 12 compras externas en la ventana frente a 8,1 esperadas; razón de tasas 1,54 (90 %: 0,78 a 2,86). Exposición por ramo de 29 % a 100 %. Sensibilidad: 7 días 0,60; 60 días 2,18 (Pagos_Seguros, Movimientos y Cajitas).
    - Chequeo previo: P(acepta) sorteada de 0,7 % a 31,6 %.
  - De `scripts/laboratorio.py` (verdad simulada, no son métricas de Lulo): +10,1 % con señal, −1,1 % si la regla tenía razón, +10,4 % con ruido y +10,6 % con la hipótesis equivocada.
  - Supuestos nuevos para validar con Lulo: el traslado del efecto del momento a ofertas, las previas, el 10 % de exploración y la ventana de 30 días (la base sugiere que el efecto está entre 30 y 60 días).
- Modelo de Claude usado: claude-opus-5-5.

## 2026-10-20 · Claude con SOKA · rama feat/equipo-modelos-v1.3 → main · sobre 4b0fc9e
- Qué cambió: (1) Se integró a `main` el aporte de Julián (v1.2) y Tomás (v1.3). Llegó como zip sin historial de git y entró tal cual en el commit 4b0fc9e. (2) M1 ya no usa «visitas a Seguros» en ningún ramo (`CONSEQUENCE_FEATURES` en `scripts/train_models.py`), y la evidencia queda en la llave `consecuencia` de `modelos.json`. Los modelos pasan de `ml-1.0` a `ml-1.1`. (3) El optimizador liblinear de M1 ahora usa la semilla 19. (4) `requirements-dev.txt` fija scikit-learn 1.8.0 y numpy 2.4.6. (5) La pestaña «Modelos» lee de `modelos.json` qué se excluye y qué ramos pasan la compuerta, en vez de un texto fijo. (6) Prueba nueva `test_model_never_uses_variables_that_follow_from_holding_insurance`. (7) `docs/MODELOS.md`, `README.md` y `CLAUDE.md` (decisión aprobada y etapa E9).
- Por qué: al revisar el aporte salió que «visitas a Seguros» es consecuencia de tener una póliza Lulo y no causa, y que era lo único que hacía pasar la compuerta a SOAT, Vida y Desempleo. Con ella, la afinidad subía el valor esperado de quien ya tiene otra póliza Lulo y bajaba el de quien no tiene ninguna, y la app se lo presentaba al cliente como «Clientes como tú». Además, el entrenamiento no era determinista: liblinear usaba el azar global y `--check` dependía de la versión instalada.
- Archivos: `scripts/train_models.py`, `lulo_app/ml/modelos.json`, `lulo_app/ml/models.py`, `public/static/v3/app.js`, `tests/test_ml.py`, `requirements-dev.txt`, `docs/MODELOS.md`, `README.md`, `CLAUDE.md`, `CAMBIOS.md`.
- Cómo se verificó:
  - `python -m pytest` → 72 passed.
  - `python -m lulo_app.core backtest` → 0 violaciones; máximo de 4 push en 30 días.
  - `python scripts/train_models.py --check` → coincide, dos veces seguidas.
  - Con la semilla de liblinear, 4 entrenamientos en procesos separados dieron el mismo archivo. Con la versión final, la escritura y dos `--check` seguidos coinciden (sha256 `eab826948ab4`). Antes de fijar la semilla, 4 corridas dieron 3 archivos distintos: cambiaban la estabilidad y el valor p de Vida.
  - Plan de campaña al corte (`engine.campaign()`): mismo ramo, canal y resultado que v1.1 en los 600 clientes (219 push, 183 banner, 84 sin autorización, 74 sin oferta y 40 de control). Cambia el valor esperado de 56 ofertas de SOAT y Viajes por la cancelación de v1.3. Total $2.394.020, frente a $2.396.652 en v1.1.
  - Demo guiada de 16 pasos, panel, móvil y pestaña Modelos con Playwright: sin errores de consola. `/v2` sin cambios.
- Consultado con SOKA: sí, el 2026-10-20. Aprobó sacar «visitas a Seguros» de M1 y reentrenar, fijar las versiones de scikit-learn y numpy, y pasar el resultado a `main`.
- Cifras nuevas y su origen:
  - Salen de `scripts/train_models.py` (llave `consecuencia` y `propension` de `modelos.json`):
    - Visitas a Seguros en 30 días: 2,52 con alguna póliza Lulo (274 clientes) frente a 1,13 sin ninguna.
    - AUC de las visitas para reconocer a quien ya tiene póliza Lulo: 0,731.
    - Entre quienes no tienen pólizas Lulo, AUC de las visitas: 0,448 para SOAT y 0,598 para Vida.
    - M1 en `ml-1.1`: SOAT AUC 0,53 (p 0,114), Vida 0,53 (p 0,229), Desempleo 0,57 (p 0,189); Hogar, Mascotas y Viajes en 0,50.
  - De la revisión de `ml-1.0` (`models.propensity` con el `modelos.json` de 4b0fc9e, entre quienes no tienen el ramo con Lulo):
    - Afinidad media de 1,13 en SOAT, 1,12 en Vida y 1,10 en Desempleo para quien tiene otra póliza Lulo, frente a 0,88, 0,88 y 0,82 para quien no tiene ninguna.
    - El modelo de Desempleo que corría en producción, con la selección por estabilidad dentro de cada pliegue (5×3), daba AUC 0,563 y no el 0,638 reportado.
    - Con la corrección de Holm por los 6 ramos, solo el SOAT pasaba.
- Modelo de Claude usado: claude-opus-5-5.

## 2026-10-20 · Tomás Carrillo con Claude · rama feat/tomas-datos-solicitud · reglas v1.3
- Qué cambió: (1) M5b en `scripts/train_models.py`: prueba si los pagos a otras aseguradoras caen en los 30 días siguientes al evento que dispara cada ramo (peaje, transferencia fija, bolsillo de vivienda, compra o bolsillo de mascotas), con lo esperado calculado por cliente y valor p por 20.000 simulaciones. (2) Reglas v1.3: capacidad de pago en la elegibilidad (prima mensual ≤ 5 % del ingreso mensual, prima de pago único ≤ saldo promedio) y comisión de pago único (SOAT, Viajes) × (1 − cancelación). (3) M4 pronostica también las renovaciones. (4) Pestaña «Modelos» del panel con renovaciones y M5b, y texto de M1 corregido (en Desempleo el perfil sí aporta). (5) Documentación: `docs/MODELOS.md`, `README.md`, `CLAUDE.md`.
- Por qué: cuatro datos de la solicitud a Lulo (Datos_Requeridos_Lulo_Bank) llegaron en la base y no se usaban para lo que se pidieron: renovaciones (1.1), cancelación (1.3), saldo e ingreso para capacidad de pago (2.2) y pagos externos para validar el momento de la oferta.
- Archivos: `lulo_app/core/rules.py`, `lulo_app/core/eligibility.py`, `lulo_app/core/catalog.py`, `scripts/train_models.py`, `lulo_app/ml/modelos.json`, `public/static/v3/app.js`, `tests/test_core.py`, `tests/test_ml.py`, `tests/test_api_v3.py`, `docs/MODELOS.md`, `README.md`, `CLAUDE.md`, `CAMBIOS.md`.
- Cómo se verificó: `python -m pytest` → 71 passed; `python -m lulo_app.core backtest` → 0 violaciones; `python scripts/train_models.py --check` → modelos.json coincide con el entrenamiento; plan de campaña al corte idéntico al de v1.2 en ramo, canal y resultado de los 600 clientes (402 ofertas, 50 cambios por el modelo).
- Consultado con SOKA: sí, según Tomás Carrillo el 2026-10-20 (Sebastián Socarrás dio permiso); el grupo valida el cambio antes de unir a `main`.
- Cifras nuevas y su origen: M5b 12 compras tras el evento frente a 8,1 esperadas, p = 0,083 (Pagos_Seguros, Movimientos y Cajitas); renovaciones 29 % a 34 % de lo emitido (Seguros_Mensual); VE fuerte SOAT $3.842 y Viajes $1.847 (Seguros_Mensual.cancelacion_pct); prima mensual máxima 2,5 % del ingreso mínimo (Clientes). Supuestos de v1.3 a validar con Lulo: el tope de 5 % y leer `cancelacion_pct` como comisión devuelta. Al reentrenar con scikit-learn 1.8 y numpy 2.4, el AUC del boosting cambió en el tercer decimal y el pronóstico de Viajes (45,5 exacto) redondea a 46.
- Modelo de Claude usado: claude-opus-5-5.

## 2026-10-16 · Julián Ordoñez con Claude · rama feat/julian-modelos · reglas v1.2
- Qué cambió: (1) seis modelos entrenados con la base: propensión por ramo (regresión logística L1 con selección por estabilidad), segmentos (k-medias), respuesta al push (beta-binomial con Bayes empírico), demanda por ramo (tendencia lineal), momento de compra (χ²) y tamaño del piloto (z de dos proporciones). (2) Reglas v1.2: el valor esperado se multiplica por la afinidad del modelo (probabilidad / tasa base, acotada a [0,5; 2]) solo en los ramos que pasan la prueba de permutación (SOAT, Vida y Desempleo); el modelo de push puede mandar la oferta a banner con un umbral de 20 %. (3) Pestaña «Modelos» en el panel, columna de afinidad en la traza, línea «Clientes como tú» en la oferta y segmento en Tu año. (4) Imágenes tomadas de capturas de la app real: foto del banner de seguros, ilustraciones de crédito, tarjeta y CDT, y logo de Seguros Mundial.
- Por qué: la fuerza de la señal era una hipótesis; los modelos la reemplazan por evidencia donde la base la tiene y dejan explícito dónde no.
- Archivos: `scripts/train_models.py`, `lulo_app/ml/` (`__init__.py`, `vector.py`, `models.py`, `modelos.json`), `lulo_app/core/rules.py`, `lulo_app/core/engine.py`, `lulo_app/core/contact.py`, `lulo_app/api_v3.py`, `lulo_app/templates/app.html`, `public/static/v3/app.js`, `public/static/v3/screens.js`, `public/static/v3/app.css`, `public/static/img/` (5 imágenes nuevas), `tests/test_ml.py`, `tests/test_api_v3.py` (versión v1.2), `requirements-dev.txt`, `docs/MODELOS.md`, `README.md`, `CLAUDE.md`.
- Cómo se verificó: `python -m pytest` → 67 passed; `python -m lulo_app.core backtest` → 0 violaciones; `python scripts/train_models.py --check` → modelos.json coincide con el entrenamiento; recorrido de la app con Playwright sin errores de consola.
- Consultado con SOKA: sí; Julián confirmó su aprobación el 2026-10-16.
- Cifras nuevas y su origen: todas salen de `scripts/train_models.py` sobre la base (sha256 5029790b7a29…) y quedan en `lulo_app/ml/modelos.json`; resumen en `docs/MODELOS.md`. El modelo cambia el ramo ofrecido a 50 de 600 clientes en el plan de campaña al corte (cálculo: `engine.campaign()` con y sin `rules.ML_PROPENSITY`).
- Modelo de Claude usado: claude-opus-5-5.

## 2026-10-14 · Claude con SOKA · rama main · versión 3 en producción
- Qué cambió: la versión 3 pasó a `main` (avance rápido desde `04f1b26`, sin reescribir historia) y quedó en producción en https://prototipo-iind.vercel.app. Antes se creó la rama `backup-main` en `04f1b26`, el `main` anterior, que queda congelada junto con `v2-cliente`. `CLAUDE.md`, `README.md` y `.claude/settings.json` se ajustaron al nuevo flujo: ramas `feat/<nombre>-<tema>` desde `main` y pull request hacia `main` que aprueba SOKA. Además, se bloquea el push a `backup-main`.
- Por qué: SOKA pidió que todo el equipo trabaje sobre la versión más completa y que las reglas de colaboración estén en `main`.
- Archivos: `CLAUDE.md` (secciones 3, 6 y 7), `README.md`, `.claude/settings.json`, `CAMBIOS.md`.
- Cómo se verificó: `python -m pytest` → 58 passed; `python -m lulo_app.core backtest` → 0 violaciones; `04f1b26` es ancestro de la rama `v3` (avance rápido posible); el Preview de Vercel del commit quedó en `success` antes de mover `main`.
- Consultado con SOKA: sí, lo pidió el 2026-10-14.
- Cifras nuevas y su origen: ninguna.
- Modelo de Claude usado: claude-opus-5-5.

## 2026-10-14 · Claude con SOKA · rama v3 · commit 5c928da
- Qué cambió: reglas de colaboración para compartir el repo con el equipo. `CLAUDE.md` con el modelo permitido, el alcance, qué es un cambio grande, la documentación obligatoria, las invariantes, el plan y el flujo de git. Además `.claude/settings.json`, que fija el modelo `best` y bloquea push a `main` y `v2-cliente`, push forzado y la edición manual de la base. También este registro, `.github/CODEOWNERS` y la plantilla de pull request.
- Por qué: SOKA va a compartir el repo con compañeros y pidió que sus instancias de Claude sigan solo lo planeado, usen el modelo más capaz, consulten los cambios grandes y documenten todo.
- Archivos: `CLAUDE.md`, `CAMBIOS.md`, `.claude/settings.json`, `.github/CODEOWNERS`, `.github/pull_request_template.md`, `README.md`.
- Cómo se verificó: `python -m pytest` → 58 passed; `.claude/settings.json` es JSON válido.
- Consultado con SOKA: sí, lo pidió el 2026-10-14.
- Cifras nuevas y su origen: ninguna.
- Modelo de Claude usado: claude-opus-5-5.

## 2026-10-10 · Claude con SOKA · rama v3 · commits 118b1d1 a 0db4181
Construcción de la versión 3, por etapas, con aprobación de SOKA en cada punto de control.

- **118b1d1 · E1 Ingesta.** Se agregaron `scripts/ingest_reto.py` y `lulo_app/dataset/` (CSV, `manifest.json`, `CALIDAD.md`). Verificación: 33 passed y reingesta idéntica byte a byte. Cifras: 444 movimientos y 118 abonos posteriores al corte excluidos; `conversion_impactados` = ventas/elegibles en 5 de 5 filas (Campanas_Previas).
- **66a483d · E2 Motor v3.** Se agregó `lulo_app/core` con reglas v1 aprobadas por SOKA: tabla de cobertura, valor esperado, control 10 %, banner al tope y 56+ excluido. Verificación: 50 passed y backtest con 0 violaciones.
- **bc80632 · Reglas v1.1.** Fecha límite primero, 7 días entre push y próximos disparos, aprobados por SOKA. Verificación: 52 passed y backtest con 0 violaciones.
- **2451b01 · E3 API v3.** Se agregaron `/api/v3` y Tu año calculado con el motor. Verificación: 57 passed. Cifra: Sebastián conserva $33 M (suma de ingresos de los 365 días del periodo).
- **8b76534 · E4 App v3.** Look de la app real; `/` sirve v3 y `/v2` conserva la versión del cliente. Verificación: 58 passed, la demo guiada de 16 pasos corre sin errores de consola y el Preview de Vercel quedó en `success`. Los colores salen de capturas de la app real.
- **0db4181 · Ajustes.** Tipografía y densidad como la app real; coberturas en el catálogo. Verificación: 58 passed y Preview en `success`.
- Modelo de Claude usado: claude-opus-5-5.
