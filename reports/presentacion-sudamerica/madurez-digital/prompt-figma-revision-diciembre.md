# Prompt para Claude con Figma · revisión de diciembre de 2026

Copia el bloque completo y adjunta las dos imágenes de referencia:

- `lamina-31-siguientes-pasos-cono.png`: la lámina nueva del cono.
- `lamina-04-idh-revisada.png`: la lámina 4 con el gráfico rehecho.

```text
Contexto: estoy terminando en Figma el deck «Digitalización en seguros · Perú y LATAM» (benchmark de cómo capturan valor las aseguradoras en ecosistemas digitales de LATAM; CoE de Experiencia – Behavioral Design, RIMAC). Hoy tiene 32 láminas. Una revisión encontró errores y suma una sola lámina nueva: la del cono de olas. Aplica todo lo que sigue.

REGLAS
- No inventes datos. Cada cifra lleva (autor, año). Si algo no se puede verificar, deja un comentario de Figma «VERIFICAR» con el motivo, en vez de inventar.
- Respeta el sistema visual del deck: tipografías, colores, grilla, pie de fuentes y footer.
- No cambies los títulos de las láminas existentes, salvo donde lo pido abajo.
- No crees ninguna lámina nueva fuera de la del cono (punto 2).
- Antes de borrar algo, ocúltalo o muévelo a una página «Descartes».
- Al terminar, dame un registro de cambios: lámina (por título) → qué cambiaste → qué quedó pendiente.

1) NUEVO ORDEN DEL DECK (33 láminas)
Se mantienen las 32 láminas actuales, con dos cambios:
- «Señales del futuro digital en el Perú» sube y va antes de «Qué queda por investigar en campo». El cierre queda así: 27 y 28 Síntesis e insights · 29 Señales del futuro digital en el Perú · 30 Qué queda por investigar en campo · 31 NUEVA: Siguientes pasos (cono de olas) · 32 y 33 Referencias.
- Renumera todos los pies de página a «N / 33».

2) LÁMINA NUEVA 31 · SIGUIENTES PASOS (imagen de referencia: lamina-31-siguientes-pasos-cono.png)
Va después de «Qué queda por investigar en campo» y antes de Referencias. Es la lámina que abre la conversación sobre la decisión. Réplicala fiel a la imagen.
- Fondo blanco. Antetítulo rojo: SIGUIENTES PASOS
- Título: La primera ola ya está en marcha; ¿qué viene después?
- Subtítulo: Tres olas de trabajo. La primera la conocemos; las otras dos son las que tenemos que decidir.
- Encabezados de ola, en una fila sobre el cono y alineados con cada banda. Cada uno tiene una línea superior de 3 px, un número pequeño, «Ola N» en Poppins Bold 28 px y una etiqueta tipo píldora:
  · 01 · Ola 1 · píldora roja con texto blanco «EN MARCHA». Línea superior roja.
  · 02 · Ola 2 · píldora lavanda (#EEF0FA) con texto navy «POR DECIDIR». Línea superior gris claro.
  · 03 · Ola 3 · igual que la ola 2.
- Cono horizontal: nace en un punto a la izquierda, a la altura del margen, rotulado «HOY» (punto negro con un halo rojo muy suave), y se abre hacia la derecha hasta el margen derecho. La boca termina en un arco. Dentro hay tres bandas separadas por frentes de ola curvos, convexos hacia la derecha, en blanco y gruesos (unos 7 px):
  · Ola 1 (la más larga, desde el vértice hasta un poco más de la mitad del ancho): encendida, con degradado de rojo oscuro (#C8001F) a rojo RIMAC (#F7052D) y rojo claro (#FF4A67). Lleva tres ondas internas blancas muy tenues (16% de opacidad). Dentro, cerca de su frente, tres tarjetas blancas con esquinas de 10 px, sombra suave y un círculo rojo con check: «Registro de dependientes», «Registro de clientes sin siniestro», «Venta en la app y la web».
  · Ola 2: apagada, lavanda (#DCE0F3 a #E7E9F6), con una onda interna punteada blanca y un «?» grande (Poppins Bold 150 px, #8C94C4) centrado.
  · Ola 3: más apagada aún (#EEF0F9 a #F6F7FB), con una onda punteada y un «?» igual, en #BCC1DC.
  · Las olas 2 y 3 llevan un contorno punteado gris muy claro (#C9CEE6): todavía no tienen forma definida.
- No agregues nada más dentro de las olas 2 y 3.
- Remate abajo a la izquierda, bajo el vértice: recuadro gris muy claro (#F3F4FA) con borde izquierdo rojo de 4 px, igual a los recuadros de remate del deck. Arriba, en rojo y mayúsculas pequeñas, «PARA CONVERSAR»; debajo: «Qué entra en la ola 2, con qué evidencia y con qué KPI lo medimos.»
- Sin pie de fuentes. Footer y numeración iguales al resto: «31 / 33».

3) DATOS QUE HAY QUE CORREGIR
a. «¿Por qué comparar a Perú con Colombia, Ecuador y México?» (IDH). Imagen de referencia: lamina-04-idh-revisada.png. Rehaz el gráfico a escala:
   · Eje horizontal, IDH 2025 (PNUD, 2026b, tabla 1), con marcas de 0,74 a 0,90 y rótulo «IDH 2025 →». Eje vertical, penetración 2023 en % del PBI (Swiss Re Institute, 2024, tabla IX), con marcas de 2% a 4% y rótulo «↑ PENETRACIÓN, 2023».
   · Puntos y etiquetas «País penetración · IDH»: Chile 4,0% · 0,897 · Brasil 3,9% · 0,798 · Colombia 3,7% · 0,798 · Uruguay 2,9% · 0,859 · México 2,5% · 0,802 · PERÚ 2,1% · 0,802 · Ecuador 1,9% · 0,784 · Argentina 1,5% · 0,861 (nuevo). Perú y México comparten IDH, igual que Brasil y Colombia: se separan solo en el eje vertical.
   · Todos los puntos del mismo tamaño. Perú en rojo; Colombia, Ecuador y México en navy (#2B3A8C); Chile, Brasil, Uruguay y Argentina con relleno blanco y borde gris. Agrega una leyenda: Perú · Comparables · Horizonte. Quita el recuadro punteado de los comparables: Brasil y Colombia quedan casi en el mismo punto.
   · Línea punteada vertical en IDH 0,85, entre los dos grupos.
   · Nota bajo el gráfico: «Comparables: IDH 0,78–0,80 y penetración de 1,9% a 3,7%. Brasil tiene el IDH de Colombia y más penetración; Argentina, un IDH mayor y la penetración más baja (1,5%): el desarrollo humano no explica solo la brecha.» Quita la frase sobre Bolivia, Paraguay y Argentina.
   · Tabla, fila «Penetración / IDH»: comparables «1,9%–3,7% PBI · IDH 0,78–0,80»; maduros «4,0%–9,0% PBI · IDH 0,90 (Chile)». Deja un comentario VERIFICAR en «9,0%»: no sale de Swiss Re (2024); ahí, Europa avanzada tiene 7,1% y el mundo, 7,0%.
   · Texto «Países con comportamiento similar»: «Comparten IDH 0,76–0,78 y penetración de 1,9%–3,1% del PBI» → «Comparten IDH 0,78–0,80 y penetración de 1,9%–3,7% del PBI».
   · Texto «En el horizonte»: «Chile (4,5% del PBI en seguros; IDH >0,83) es lo que diferencia a Perú (1,9%)» → «Chile (4,0% del PBI en seguros; IDH 0,897) es lo que diferencia a Perú (2,1%)».
   · Pie: «Swiss Re Institute (2024), penetración 2023 · PNUD (2026b), IDH 2025 · Banco Mundial (2025)».
   · Como ahora hay dos fuentes del PNUD de 2026, en «Entrar en las nuevas dinámicas colectivas» cambia «PNUD (2026)» por «PNUD (2026a)» en el pie (diagnóstico de microseguros).
b. «Vender en ecosistemas de terceros»: en el pie, «Gestión (2026a, 2026b)» → «Gestión (2026a)». En la síntesis, «En Perú, Yape Pacífico vende y gestiona por Yape» → «En Perú, Pacífico vende y gestiona dentro de Yape».
c. «Recortar tiempos y costos operativos con IA»: «(Bain)» → «(Bain & Company, 2022)».
d. «Reducir el gasto en siniestros»: «En Perú, Mapfre deriva a sus centros de atención primaria» no tiene fuente. Quita la frase, o déjala con un comentario VERIFICAR si tienes la fuente.
e. «Escalar la venta y el siniestro 100% digital»: la frase sobre que en Perú la venta directa funciona mejor en productos obligatorios o de precio bajo es un dato de RIMAC (SOAT 21,2% frente a vehicular 1,3%). Agrega «RIMAC (2026a)» al pie.
f. «Equipar y potenciar corredores»: quita «USO INTERNO» de la nota; debe decir «EN RIMAC · Back to Basics diseñó un copiloto… aún no se ejecuta. (RIMAC, 2026b)». En el pie, «Mapfre (2025)» → «Mapfre (2026)», que es la fuente de «A Tu Lado».
g. «Procesos + pagos ágiles y one click»:
   · Síntesis: «TAPP se prueba en diciembre de 2026 y opera desde 2027, e Indecopi exige consentimiento expreso: la vía es que el cliente elija el débito, no una casilla premarcada.» → «TAPP arranca su piloto en diciembre de 2026, y el débito programado llegaría desde 2027. La vía es que el cliente elija el débito de forma expresa, no una casilla premarcada.»
   · Caso Pix Automático: «MAG Seguros y Tokio Marine ya cobran primas por esa vía» → «el sector seguros ya lo adopta» (la fuente no nombra a esas aseguradoras).
   · Caso Justos, columna de cifra: «Sin cifra publicada».
   · Encabezado: «2 CASOS REGISTRADOS · TODOS CON CIFRA DE CAPTURA DE VALOR» → «2 CASOS REGISTRADOS · 1 CON CIFRA».
h. «Awareness y venta por IAs de suscripción»: «51% la usará para comparar seguros» → «en el mundo, 51% la usará para comparar seguros».
i. «Pacífico»: subtítulo «el asistente de IA no resuelve» → «el asistente de IA no resuelve en ventas». Quita «Revista Economía (2023)» del pie: el bloque de Yape ya no está.
j. «Síntesis e insights» (1/2):
   · Insight 02: «bancos y retail, 42%; corredores, 29%» → «bancos y retail, 44%; corredores, 30%».
   · Insight 04: deja un comentario VERIFICAR en «WhatsApp concentra 21% del gasto en e-commerce» (fuente secundaria, no verificada).
   · Pie: «RIMAC (2026), datos internos de clientes, USO INTERNO» → «RIMAC (2026a), datos de clientes».
k. «Síntesis e insights» (2/2):
   · Insight 05: «La IA ya es de uso masivo en el Perú, cerca del promedio mundial, es importante considerar este canal.» → «La IA ya la usa 1 de cada 6 peruanos, cerca del promedio mundial: es un canal a considerar.»
   · Insight 06: «pesan poco frente al banco o la FFVV» → «pesan poco frente al banco».
   · Insight 07: cambia su marca de color al nivel HIPÓTESIS (gris): en RIMAC falta el dato clave.
l. «Señales del futuro digital en el Perú»:
   · Tarjeta de Walmart: «convertía tres veces menos que sus otros canales» → «convertía un tercio de lo que convertía su propia web».
   · Pie: agrega «Axios (2026)» y cambia «RIMAC (2026)» por «RIMAC (2026a)».
   · Comentario VERIFICAR en la referencia El Peruano (2026d): la nota del ENFEN que verificamos es del 30 de noviembre de 2026 (elperuano.pe/noticia/310031), no del 18 de diciembre.
m. «Qué queda por investigar en campo»: en el pie, «RIMAC (2026)» → «RIMAC (2026a)».

4) CALIFICACIÓN EN TIENDA PARA MAPFRE Y PACÍFICO
En la franja «OTROS CANALES» de cada una, agrega un bloque con etiqueta «EN LA TIENDA», igual al de La Positiva:
- Mapfre: «La app tiene una calificación de 4,5 sobre 5 en App Store Perú, con 1.147 opiniones. (Apple, 2026)»
- Pacífico: «Mi Espacio Pacífico tiene una calificación de 3,0 sobre 5 en App Store Perú, con 479 opiniones. (Apple, 2026)»
Agrega «Apple (2026)» al pie de ambas láminas.

5) AGENDA Y PORTADA
- Portada: «BENCHMARK LATINOAMÉRICA · NOVIEMBRE DE 2026» → «… · DICIEMBRE DE 2026».
- Agenda 03: «Chile, Brasil, Uruguay y Argentina: escala, corredor, IA y cobro.» → «Chile, Brasil y Argentina, con referencias de fuera de la región: escala, corredor, IA y cobro.» (No hay casos uruguayos; Río Uruguay Seguros es argentina.)
- Agenda 05: «Siete conclusiones, lo que falta investigar y señales del futuro.» → «Siete conclusiones, señales del futuro, lo que falta investigar y la decisión.» (sigue el nuevo orden del cierre)

6) ERRATAS
- «Operaciones complejas con IA en el back»:
  · «Valida automática de características» → «Valida automáticamente características».
  · «(een WhatsApp» → «(en WhatsApp».
  · Quita la coma final en «gestiona pagos y cotiza o vende pólizas),» y cierra con punto.
  · «decisiones de siniestros ; cotización» → «decisiones de siniestros; cotización».
- «Procesos + pagos ágiles y one click»:
  · «conducta financiera : 86%» → «conducta financiera: 86%».
  · «sin la necesidad de» → «sin necesidad de».
- «Entrar en las nuevas dinámicas colectivas»: «6°del ranking» → «6.° del ranking».
- «Mapfre: Una app» → «Mapfre: una app».
- «Pacífico:  Recurrencia» → «Pacífico: recurrencia» (doble espacio y mayúscula).
- «Lo digital ya funciona pero fuera de la app»:
  · «chequeo anual .» → «chequeo anual.»
  · «No ganamos empujando a descargar por descargar sino ganamos estando…» → «No ganamos empujando a descargar por descargar, sino estando…»
  · Unifica «Latam» y «LATAM» como «LATAM».
- «Resuelven fuera de la app»:
  · «Las aplicaciones se usa» → «Las aplicaciones se usan».
  · «n =2» → «n = 2».
```
