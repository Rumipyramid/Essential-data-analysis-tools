# Prompt final para corregir el deck en Figma

Copiar el bloque completo.

```text
Contexto: estoy terminando en Figma el deck «Digitalización en seguros · Perú y LATAM» (benchmark de cómo capturan valor las aseguradoras en ecosistemas digitales de LATAM, CoE de Experiencia – Behavioral Design, RIMAC). Una revisión detectó correcciones. Aplícalas en Figma siguiendo estas reglas:

REGLAS
- NO cambies la numeración de páginas: la corregiremos al final.
- NO toques estas láminas, que se trabajan por otra vía:
  · «En Perú, la familia pesa más que el sistema»
  · «En Perú, el hábito digital está aún en construcción»
  · «Digitalización no es formalización de la economía»
  · Las dos láminas de «Conclusiones»: se rehicieron aparte con ocho conclusiones y se reemplazan completas.
  · «Crear funcionalidades que generen frecuencia» y «Funcionalidades ad hoc para poblaciones específicas»: se fusionaron en una sola lámina, «Crear recurrencia que mueva otros KPIs», que se rehízo aparte y reemplaza a la primera. Conserva en el marco de la derecha la imagen de la lámina de frecuencia original. La segunda va a «Descartes» (ver punto 18).
  · Las tres láminas sobre lo que escuchamos en las entrevistas: las tituladas «Lo digital ya funciona, pero fuera de la app: en el banco y en WhatsApp» y «Resuelven fuera de la app».
  · «Lo digital ya funciona, pero fuera de la app: en el banco y en WhatsApp» (30/36): se rehízo aparte, con las entrevistadas anonimizadas, datos de RIMAC por columna y casos LATAM citados; se reemplaza completa.
  · «Señales del futuro digital en el Perú» (31/36): se rehízo aparte con el título «Los rieles llegan solos; la demanda hay que fabricarla», cinco frentes (riel, demanda y qué vigilar) en versión minimalista, sin recuadro de cierre y con las fuentes solo en el pie; se reemplaza completa. Si alguna otra lámina remite a «seis movimientos», cámbialo a «cinco frentes».
  · «Qué queda por investigar en campo» (35/36): se rehízo aparte con el título «Sabemos dónde se pierde al cliente; falta saber por qué» y ocho preguntas nuevas, cada una con hipótesis, lo que ya sabemos y qué decide; se reemplaza completa.
- No inventes datos. Cada cifra lleva (autor, año). Si un dato que te pido no lo puedes verificar, déjalo marcado con un comentario en Figma «VERIFICAR» en vez de inventar.
- Respeta el sistema visual del deck (tipografías, colores, grilla, pie de fuentes, footer).
- Antes de borrar una lámina, ocúltala o muévela a una página «Descartes» en Figma.
- Los puntos van numerados del 1 al 18; los marcados «No hacer nada» no se ejecutan.
- Al terminar, dame un registro de cambios: lámina (por título) → qué cambiaste → qué quedó pendiente.

CORRECCIONES

1) ANONIMIZAR ENTREVISTADAS (prioridad máxima)
En todo el deck, salvo las tres láminas de entrevistas excluidas arriba, reemplaza «Silvi» → «Mujer, 40» y «Lindsay» → «Mujer, 45». Incluye notas del presentador, capas ocultas, pies de fuente y la lámina de Conclusiones. Avísame en el registro si encontraste los nombres en alguna lámina fuera de esas tres.

2) (Láminas de entrevistas que se repiten: se trabajan aparte. No hacer nada.)

3) ACTUALIZAR LAS REFERENCIAS
La lámina «Referencias» no coincide con lo que citan los pies: faltan fuentes citadas y sobran fuentes que ninguna lámina cita. Ya hicimos el cruce completo y verificamos las fuentes.
a. Reemplaza todo el contenido de «Referencias» por esta lista, en orden alfabético, con el mismo estilo de la lámina actual (sin URL). Si no cabe en una página, divídela en dos láminas («Referencias (1/2)» y «(2/2)»). En las entradas marcadas [VERIFICAR] no pongas la marca en el texto: deja un comentario de Figma «VERIFICAR» sobre esa entrada.

  AAPC. (2025). Taking a stand against AI denials.
  ABC Economía. (2026). Aseguradora Solidaria y sus más de 300 APIs.
  Allianz Türkiye. (2026, 14 de agosto). Allianz Türkiye yapay zekâyı iş modelinin merkezine taşıyor [Comunicado de prensa].
  American Medical Association. (2025). AMA survey indicates prior authorization wreaks havoc on patient care [Comunicado de prensa].
  APESEG. (2023). Construyamos confianza: la apuesta del Insurance Day 2023 [Resultados del estudio de BCG sobre el consumidor de seguros].
  Artemis. (2026). [Bono o seguro paramétrico citado en la lámina de microseguros].  [VERIFICAR]
  Asia Insurance Review. (2026, 1 de mayo). [Ping An: ventas con apoyo de IA en el 1T de 2026].  [VERIFICAR]
  Bain & Company. (2022). Canais digitais melhoram avaliação de seguradoras, aponta o NPS Prism da Bain [Comunicado de prensa].
  Banco Central de Reserva del Perú. (2022). Recuadro 9: Caracterización de los no bancarizados en Perú: microdata de la ENAHO. En Reporte de Estabilidad Financiera, noviembre 2022 (p. 86).
  Banco Mundial. (2025). The Global Findex Database 2025 [Base de datos].
  Banerjee, A., Duflo, E. y Hornbeck, R. (2014). Bundling health insurance and microfinance in India: There cannot be adverse selection if there is no demand. American Economic Review, 104(5), 291–297.
  BBVA. (2026a, 26 de agosto). BBVA México lanza Club Seguro para ampliar el acceso al seguro de autos y motocicletas.
  BBVA. (2026b, 24 de febrero). BBVA Seguros pagó más de 519 mil siniestros por más de 44,913 millones de pesos en 2025.
  BCP. (2026). Asesor BCP en ChatGPT [Canal piloto de asesoría en tarjetas de crédito, observado en diciembre de 2026].
  Blumenstock, J., Callen, M. y Ghani, T. (2018). Why do defaults affect behavior? Experimental evidence from Afghanistan. American Economic Review, 108(10), 2868–2901.
  BNP Paribas Cardif Perú. (2026). Memoria anual 2025.
  Burgdorf, J. G., Fabius, C. D. y Wolff, J. L. (2023). Use of provider-sponsored patient portals among older adults and their family caregivers. Journal of the American Geriatrics Society, 71(4), 1177–1187.
  Capgemini y LIMRA. (2026, 10 de septiembre). World Life Insurance Report 2027 [Comunicado de prensa].
  Conduit Health Partners. (s. f.). Medical Mutual nurse triage case study.
  Congreso de la República del Perú. (2024). [Informe o dictamen sobre las AFOCAT: 41 asociaciones].  [VERIFICAR]
  Congreso de la República del Perú. (2025). Ley N.° 32323 [Modifica el artículo 58 del Código de Protección y Defensa del Consumidor]. Diario Oficial El Peruano.  [VERIFICAR]
  CQCS. (2024, 15 de julio). Tokio Marine encurta prazo de pagamento de sinistros no seguro auto.
  CQCS. (2026a, 3 de septiembre). Bradesco Seguros e Segura lançam modelo que combina inteligência artificial e atendimento humano para apoiar vendas de mais de 1.200 corretores.
  CQCS. (2026b, 25 de junio). Porto simplifica jornada de sinistro e investe em novos recursos.
  Cummins, J. D. y Doherty, N. A. (2006). The economics of insurance intermediaries. Journal of Risk and Insurance, 73(3), 359–396.
  Darío Celis. (2026, 27 de agosto). Seguros SURA apuesta por la IA para anticipar riesgos y acelerar la atención a clientes.
  DaviPlata. (s. f.). Seguro de Vida DaviPlata.
  De Toma, S. (2025, 1 de septiembre). Las aseguradoras argentinas que usan IA para vender, prevenir y resolver más rápido. El Cronista.
  Dercon, S., Hill, R. V., Clarke, D., Outes-León, I. y Taffesse, A. S. (2014). Offering rainfall insurance to informal insurance groups: Evidence from a field experiment in Ethiopia. Journal of Development Economics, 106, 132–143.
  Diario Financiero. (2025, 14 de febrero). Aseguradora Southbridge alcanza 25% del mercado SOAP y supera 1,3 millones en ventas.
  EbankingNews. (2026). [Papaya Insurtech lanza Papaya Claim AI].  [VERIFICAR]
  El Cronista. (2026, julio). ¿Tu seguro médico tarda en responder? La IA ya procesa el 40% de los siniestros en el país.
  El Peruano. (2026a). SBS anuncia que publicará en julio el reglamento del BaaS y a inicios del 2027 la norma del open finance.
  El Peruano. (2026b). [Nota sobre las AFOCAT].  [VERIFICAR]
  El Peruano. (2026c, 12 de octubre). Inteligencia artificial en Perú alcanza adopción de 17,3% y Microsoft ve potencial de crecimiento.
  El Peruano. (2026d, 5 de octubre). Finanzas abiertas: SBS abre consulta pública sobre proyecto de reglamento.
  El Peruano. (2026e, 5 de noviembre). ¿Quieres ahorrar más? Nueva norma permitirá ampliar la oferta de productos financieros.
  El Peruano. (2026f, 30 de noviembre). Enfen ratifica que Niño costero mantendrá su intensidad extraordinaria hasta febrero de 2027.
  FID Seguros. (2026). Memoria anual integrada 2025.
  Fintech News Hong Kong. (s. f.). Digital insurance grown 20 times but traditional channels still dominant in China [Reseña del informe de KPMG y ZhongAn].
  Forbes Chile. (2025, 17 de marzo). Betterfly cierra en cinco países y despide a 30 empleados por plan de reestructuración.
  Forbes México. (2026). [Siniestralidad de gastos médicos: 72% en 2024 y 77% en 2025, con datos de la AMIS].  [VERIFICAR]
  Forbes Perú. (2022, 21 de abril). Interseguro proyecta crecimiento de doble dígito en 2022 y mayores ventas en su canal digital.
  Forbes Perú. (2025). [Nota sobre Interseguro citada en RIMAC (2026b)].  [VERIFICAR]
  Gan@Más. (2026). Credicorp redefine su estrategia para rentabilizar la escala de su ecosistema financiero.
  Gestión. (2026a, 22 de abril). Lanzan seguros desde S/ 3 para protección en viajes.
  Gestión. (2026b, 31 de julio). Personas podrán protegerse de terremotos y lluvias con seguros más fáciles.
  Gestión. (2026c). SBS alista plan para seguros baratos y ágiles.
  Grand View Research. (2026). Insurance brokerage market report.
  Impacto TIC. (2026, 28 de mayo). Transformación de Seguros Bolívar mediante la arquitectura de datos e IA.
  INDECOPI. (2025). Indecopi exhorta a las empresas a cumplir con nueva ley que prohíbe llamadas spam y anuncia drásticas acciones por incumplimiento [Nota de prensa].
  INDECOPI. (2026). Resolución N.° 2727-2026/SPC-INDECOPI [Sanción a Pacífico Seguros por S/ 118.195].  [VERIFICAR]
  Índice24. (2026). [Cobertura de la meta de BBVA Seguros].  [VERIFICAR]
  Infobae. (2025, 26 de marzo). Indecopi abre proceso de sanción a conocida empresa por llamadas spam: enfrentaría multa de más de S/ 2 millones.
  Infobae. (2026, 25 de junio). BBVA realizó llamada spam a cliente sin su consentimiento e Indecopi lo multó con S/ 63.800.
  InfoMoney. (2024, 15 de octubre). Open Insurance registra 16,5 milhões de transações no último ano.
  Instituto Nacional de Estadística e Informática. (2025a). Estadísticas de las tecnologías de información y comunicación en los hogares: octubre-noviembre-diciembre 2024 (Informe técnico).
  Instituto Nacional de Estadística e Informática. (2025b). [Empleo informal 2024: 70,9%].  [VERIFICAR]
  Instituto Nacional de Estadística e Informática. (2026). Estadísticas de las tecnologías de información y comunicación en los hogares: II trimestre 2026 (Informe técnico N.° 03).
  Insurance Business UK. (2026). UK insurers warned privacy concerns are stalling telematics pricing adoption.
  Insurance Journal. (2026). [Ping An, resultados del 1T de 2026].  [VERIFICAR]
  Interseguro. (2023). Memoria anual 2022.
  Interseguro. (2026). Memoria anual 2025.
  IT Sitio. (2026). Sofía apuesta por la salud digital como inversión estratégica para las empresas.
  Justos. (2026, 25 de agosto). Justos adota Pix Automático no seguro auto para evitar cancelamento por esquecimento [Comunicado de prensa]. Legismap.
  KCH FM. (2026, 25 de febrero). Seguros Alianza repotencia su canal de WhatsApp Business con «Ali», su asistente virtual 24/7.
  La Positiva Seguros. (2026). La Positiva Seguros (versión 7.7.3) [Aplicación móvil]. App Store Perú. Consultada en diciembre de 2026.
  La Positiva Seguros. (s. f.). Atención de siniestros leves por WhatsApp.  [VERIFICAR]
  Latino Insurance y AMIS. (2026). [IA en siniestros de gastos médicos en México].  [VERIFICAR]
  Lemonade. (2026). Lemonade announces first quarter 2026 financial results.
  Let's Money. (2026a). [Facturación de R$ 200 millones y punto de equilibrio de Pier].
  Let's Money. (2026b). Pix Automático: 1 ano, R$ 1 bilhão por mês.
  Let's Money. (2026c). [Pier y Aviva venden seguros dentro de ChatGPT].
  LoJack México. (2026). [Recuperación de vehículos robados, con datos de la AMIS].  [VERIFICAR]
  Madrian, B. C. y Shea, D. F. (2001). The power of suggestion: Inertia in 401(k) participation and savings behavior. The Quarterly Journal of Economics, 116(4), 1149–1187.
  Maister, D. H. (1985). The psychology of waiting lines. En J. A. Czepiel, M. R. Solomon y C. F. Surprenant (Eds.), The service encounter (pp. 113–123). Lexington Books.
  Mapfre. (2026, 23 de abril). Mapfre promotes protection for small entrepreneurs in Peru with new microinsurance products.
  Mapfre Perú. (2026a). App Mapfre Perú [Aplicación móvil, observada en diciembre de 2026].
  Mapfre Perú. (2026b). Sumar Salud: descripción de beneficios [Tabla de beneficios del plan].
  Mapfre Perú. (2026c). Conoce tus beneficios [Catálogo de descuentos para clientes].
  Marchi, R., Dogliani, G. y Craddock, C. (2026, 21 de julio). No mercado de seguros, o corretor escolhe quem o ajuda a crescer. Brazil Journal.
  Mercado Pago. (2026, 13 de julio). Mercado Pago expande oferta de seguros com IA e chega a 11 milhões de clientes no Brasil. Legismap.
  Mobarak, A. M. y Rosenzweig, M. R. (2013). Informal risk sharing, index insurance, and risk taking in developing countries. American Economic Review, 103(3), 375–380.
  Morreel, S., Philips, H., De Graeve, D., Monsieurs, K. G., Kampen, J. K., Meysman, J., Lefevere, E. y Verhoeven, V. (2021). Triaging and referring in adjacent general and emergency departments (the TRIAGE trial): A cluster randomised controlled trial. PLoS ONE, 16(11), e0258561.  [VERIFICAR]
  Multibagg. (2026). [Presentación a inversionistas de Aditya Birla Health Insurance].
  NPR. (2018, 23 de mayo). Anthem policy discouraging «avoidable» emergency room visits faces criticism.
  OCTO Telematics. (s. f.). Customer story: SURA.
  Organismo Supervisor de Inversión Privada en Telecomunicaciones [Osiptel]. (2026). Encuesta Residencial de Servicios de Telecomunicaciones (ERESTEL) 2025 [Resultados reseñados por Gestión, 20 de mayo de 2026].
  Pacífico Seguros. (2026a). App Pacífico [Aplicación móvil, observada en diciembre de 2026].
  Pacífico Seguros. (2026b). Memoria 2025.
  Pacífico Seguros. (2026c). Términos y condiciones del uso de la asistente virtual Vera.
  Perú Retail. (2026, 3 de julio). BCRP lanzará TAPP: cómo funcionará la nueva plataforma de pagos inmediatos.
  Perú21. (2026). [Nota sobre las AFOCAT].  [VERIFICAR]
  Ping An. (2026). Results report for the first quarter of 2026.
  Portafolio. (2024). Más de 12.000 mujeres rurales cuentan con protección ante los efectos del cambio climático.  [VERIFICAR]
  Prensa Aseguradora. (2026, 17 de noviembre). Cartera digital Río Uruguay Seguros.
  Proactivo. (s. f.). La Positiva desarrolla seguros para la adaptación al cambio climático.
  Programa de las Naciones Unidas para el Desarrollo. (2024). Informe sobre Desarrollo Humano 2023/2024.
  Programa de las Naciones Unidas para el Desarrollo. (2026). Diagnóstico de microseguros en el Perú.
  Quálitas. (2025). Integrated annual report 2024.
  Revista Apólice. (2026, 1 de octubre). Porto automatiza 70% dos sinistros de roubo e furto.
  Revista Economía. (2023, 18 de mayo). Pacífico: ahora puedes pagar tus seguros por Yape.
  RIMAC. (2026a). Benchmark de seguros digitales [Matriz no publicada, corte del 11 de noviembre de 2026].
  RIMAC. (2026b). Cliente digital RIMAC: radiografía del cliente digital y funcionalidades asociadas [Presentación interna no publicada].
  RIMAC. (2026c). Entrevistas en profundidad a dos usuarias de aplicaciones de aseguradoras [Datos no publicados].
  RIMAC. (2026d). Back to Basics: fuerza de ventas de Vida Individual [Documento de proyecto no publicado].
  Romanelli, R. J., Parkinson, S., Phillips, W., Stockwell, S. y Van Stolk, C. (2023). The Vitality Active Rewards with Apple Watch benefit: A follow-up study (RR-A2623-1). RAND Corporation.
  S&P Global. (2026). Insurify CEO flags overreaction to new AI app as brokers take a hit.
  Saurit Román, N. (2021, 17 de febrero). Mercado Libre, una amenaza que nos debe unir. Revista Seguros.
  Seguros Bolívar. (2025). Café Seguro [Presentación].
  Semana. (2026, 4 de agosto). Seguros Mundial creció 21 % en seguros generales y abrió nueva sede administrativa en Bogotá.
  Startups.com.br. (2023, 12 de enero). Insurtech Pier demite cerca de 39% da força de trabalho.
  Sunstein, C. R. (2021). Sludge: What stops us from getting things done and what to do about it. MIT Press.
  Superintendencia de Banca, Seguros y AFP y CAF. (2026). Encuesta de medición de capacidades financieras: Perú 2026.
  Superintendencia de Banca, Seguros y AFP. (2023). Encuesta de servicios de seguros: informe de resultados.
  Superintendencia de Banca, Seguros y AFP. (2026). Resolución SBS N.° 02260-2026: Reglamento de seguros paramétricos. Reseñada por El Peruano.
  Swiss Re Institute. (2024). World insurance: Strengthening global resilience with a new lease of life (sigma 3/2024).  [VERIFICAR]
  Thaler, R. H. (2018). Nudge, not sludge. Science, 361(6401), 431.
  The Korea Times. (2025, 6 de febrero). Life insurers still favor face-to-face sales in digital era.
  Todo Riesgo. (2026). Ranking de mayor producción: 50 compañías patrimoniales y mixtas, diciembre 2025 [Con datos de la SSN].
  Tran, L. D., Rose, L., Suzuki, R., Urech, T. y Vashi, A. (2023). [Tele-triaje de enfermería y uso de urgencias en el VA]. Health Affairs Scholar, 1(6), qxad079.  [VERIFICAR]
  Venanzi, A. (2018, 20 de noviembre). La Equidad Seguros: estudio de caso [Presentación]. ICMIF Americas Conference, Cartagena, Colombia.
  Vitality Group. (2024). Independent actuaries confirm methodology in Vitality's impact study [Revisión actuarial de Arbital Health].
  Vodanovic, L. (2026). Nace TAPP para modernizar los pagos digitales en el Perú. Gestión.
  Yape. (2026). Mundo Protección [Aplicación móvil, observada en noviembre de 2026].

b. Ajusta las citas en los pies de cada lámina para que coincidan con la lista (cambian letras y autores):
  - Gestión (2026b, 2026c, 2026d) → Gestión (2026a, 2026b, 2026c).
  - El Peruano (2026b) → El Peruano (2026a); El Peruano (2026), sobre AFOCAT → El Peruano (2026b).
  - Perú Retail (2026a) → Perú Retail (2026).
  - BBVA (2026) → BBVA (2026b).
  - KPMG y ZhongAn → Fintech News Hong Kong (s. f.).
  - KFF y Bloomberg Law → AAPC (2025).
  - «Medical Mutual: case study de su proveedor» → «Conduit Health Partners (s. f.), case study del proveedor, sin auditoría».
  - TRIAGE trial (2021) → Morreel et al. (2021).
  - AMA (2024-2025) → American Medical Association (2025).
  - ICMIF (2018) → Venanzi (2018).
  - Back to Basics FFVV (fuente interna) → RIMAC (2026d).
  - Swiss Re Sigma 2024 · PNUD (IDH) → Swiss Re Institute (2024) · PNUD (2024).
  - «Apps de Mapfre Perú / de Pacífico Seguros observadas» → agrega la cita Mapfre Perú (2026a) o Pacífico Seguros (2026a) al inicio de esos pies.
  - INDECOPI (2025, 2026): INDECOPI (2026) es la resolución de la multa a Pacífico (punto 4).
  - Ley 32323: cítala como Congreso de la República del Perú (2025) donde aparezca (punto 14).
c. Quedan fuera de «Referencias» porque ninguna lámina las cita: Gestión (2026, 1 de julio; estudio de Aurum sobre IA), Soleymanian, Weinberg y Zhu (2019), Agraria.pe (2025), Allianz Türkiye (2025), APESEG (2021), Banco Mundial (2026) WGI, CAF y SBS (2022), Credicorp (2024), Moneda 170 y 197 (BCRP), Descubre.vc (2025), El Peruano «¿Choque o robo?», Gestión «Ganancias bajan», Infomercado (2025), Infonegocios (2018), MAPFRE Economics (2025), McKinsey (2025), OIT ILOSTAT (2026), Perú Retail «IFS», RPP (2026). Si la fila de Pacífico en «Vender en ecosistemas de terceros» (17 M de usuarios de Yape, >1 M de clientes) se armó con RPP o Descubre.vc, repón esa referencia y cítala en el pie.
d. Si al crear la lámina de La Positiva (punto 7a) usas fuentes nuevas, agrégalas a la lista en APA. Proactivo (s. f.) ya está.

4) PACÍFICO YA FUE MULTADO (lámina «Lo que nos limita», columna Consentimiento)
Cambia «INDECOPI abrió proceso de sanción a Pacífico Seguros (2025)» por: «INDECOPI multó a Pacífico Seguros con S/ 118.195 por llamadas sin consentimiento (Res. 2727-2026/SPC)». Verifica el número de resolución y el monto en la fuente antes de dejarlo; si no puedes, márcalo «VERIFICAR». Cita «INDECOPI (2026)» en el pie; ya está en la lista del punto 3.

5) (Se resuelve en otra vía. No hacer nada.)

6) (Numeración: no hacer nada por ahora.)

7) LA AGENDA Y LAS PORTADAS PROMETEN COSAS QUE NO ESTÁN
a. CREA UNA LÁMINA DE LA POSITIVA. La agenda («Pacífico, Mapfre y La Positiva») y la portada de la sección 05 la prometen, y no existe. Hazla con el mismo formato que «Mapfre: la app es para la urgencia y el trámite» y «Pacífico: primero el consentimiento, después la IA»:
   - Ubicación: justo después de la lámina de Pacífico.
   - Eyebrow: «EN SUS APLICACIONES · COMPETENCIA EN PERÚ».
   - Título: «La Positiva: la app gestiona, WhatsApp atiende».
   - Subtítulo: «Pólizas y cuotas al centro, catálogo completo y servicios de uso; para la urgencia, botones de WhatsApp y llamada.»
   - Logo de La Positiva arriba a la derecha, como en Mapfre y Pacífico.
   - 4 capturas de su ficha en App Store Perú (versión 7.7.3), recortadas a la pantalla del teléfono, sin el fondo naranja ni los textos promocionales. Te paso los recortes en el HTML de referencia (img-competencia/lp1.jpg a lp4.jpg). Lectura bajo cada una, en este orden:
     1. Home: «El home abre con pólizas y cuotas; WhatsApp y llamada, arriba a la derecha.»
     2. Servicios: «Servicios de uso: chofer de reemplazo, talleres, atención médica y Farma Delivery.»
     3. Compras: «Vende todo su catálogo en la app, del SOAT al seguro de inversión.»
     4. Mis pagos: «Muestra las cuotas pendientes por póliza y cuáles están en débito automático.»
   - Debajo de las capturas, una franja «OTROS CANALES» con tres bloques cortos, cada uno con una etiqueta de canal:
     · WHATSAPP: «El choque leve se reporta por WhatsApp con placa, ubicación y fotos, sin procurador.» (La Positiva Seguros, s. f.)
     · EN LA TIENDA: «La app tiene una calificación de 2,2 sobre 5 en App Store Perú, con 103 opiniones.» (La Positiva Seguros, 2026)
     · EN ENTREVISTA (etiqueta en rojo): «Una usuaria resolvió su choque con una llamada y un enlace de WhatsApp en menos de 10 minutos, y borró la app "por un tema de espacio".» (Mujer, 40)
   - Pie: «La Positiva Seguros (2026, s. f.) · RIMAC (2026c) · Capturas de la ficha de La Positiva Seguros en App Store Perú, consultada en diciembre de 2026 · Lectura: elaboración propia».
   Reglas de esta lámina:
   - Las capturas son de la tienda: las publica la empresa con datos de ejemplo («July»). No digas «capturas propias».
   - La ficha dice que en la app también se atienden siniestros con seguimiento del procurador. Las capturas no muestran esa opción en el home; por eso el título habla de dónde está la urgencia en el home, no de que la app no la tenga.
   - No uses «agendar citas en la app Zona Positiva» ni «IA contra el fraude»: no se pudieron verificar.
   - Trusty no es una funcionalidad; no lo pongas.
   Como antecedente ya citado en Referencias: «Proactivo (s. f.). La Positiva desarrolla seguros para la adaptación al cambio climático». No lo uses en esta lámina: es producto, no app.
a2. COMPLEMENTA LAS LÁMINAS DE MAPFRE Y PACÍFICO CON OTROS CANALES. El foco sigue siendo la app: no toques título, capturas ni lecturas. Agrega debajo de las capturas la misma franja «OTROS CANALES» de la lámina de La Positiva, con tres bloques cortos con etiqueta de canal, y suma las citas al pie. Para que quepa, reduce un poco la altura de las capturas. Mapfre se queda con sus 3 capturas; Pacífico, con 4:
   - Mapfre: WEB «Su web de clientes replica la app: videoconsulta, chat médico 24/7 y un autoevaluador con IA para el triaje.» (Mapfre Perú, 2026b) · WEB · APP «Los descuentos para clientes se muestran desde la app o desde la web de clientes.» (Mapfre Perú, 2026c) · WHATSAPP «En "A Tu Lado", su asistente de IA en WhatsApp ayuda al asesor de la microfinanciera, no al cliente.» (Mapfre, 2026). Pie: Mapfre Perú (2026a, 2026b, 2026c) · Mapfre (2026). La cita actual «Mapfre Perú (2026)» pasa a «Mapfre Perú (2026a)».
   - Pacífico: WEB · WHATSAPP · SMS «Vera atiende en la web y en WhatsApp; el cliente se identifica con una clave que le llega por SMS o correo.» (Pacífico Seguros, 2026c) · POSVENTA «Vera completó más de 330 mil transacciones en 2025, y la mitad de los choques leves se declara en menos de 5 minutos.» (Pacífico Seguros, 2026b; cifras de la empresa) · YAPE «Las primas en soles se pagan desde "Yapear servicios", sin entrar a la app de Pacífico.» (Revista Economía, 2023). Pie: Pacífico Seguros (2026b, 2026c) · Revista Economía (2023). La cita actual «Pacífico Seguros (2026)» pasa a «Pacífico Seguros (2026a)».
   - En Pacífico, la lectura «asistente de IA poco resolutivo en ventas» se mantiene: la memoria dice que Vera completó más de 330 mil transacciones, pero son de posventa. No quites «en ventas».
   - No pongas cifras de Mapfre que no estén en estas fuentes. La meta de 250.000 clientes de «A Tu Lado» es una meta, no un resultado: no la uses.
b. El subtítulo de la portada de la sección 05 pregunta «¿y dónde estamos nosotros?», pero RIMAC no aparece en la sección. Cambia el subtítulo a «¿Qué hacen aquí los competidores?» o déjame un comentario proponiendo una lámina de RIMAC.
c. Los grupos de países no coinciden. La agenda dice «El horizonte: Brasil, Chile, Uruguay y Turquía»; la lámina «¿Por qué comparar a Perú con Colombia, Ecuador y México?» dice «En el horizonte: Chile, Brasil, Argentina»; y Argentina aparece en los dos grupos (Sancor y La Segunda en «parecidos»; La Segunda, Río Uruguay y La Caja en «horizonte»). Unifica con una sola definición y aplícala en agenda, portadas y láminas índice:
   - Parecidos a Perú: Colombia, Ecuador, México.
   - Horizonte: Chile, Brasil, Uruguay, Argentina (país puente).
   - Referencias fuera de la región: Turquía, India, China, EE. UU., global.
   Donde un caso no sea del grupo de su sección, márcalo con su etiqueta de país (como ya se hace con «FUERA DE LA REGIÓN»).

8) NOMBRES DE CLÚSTERES DISTINTOS ENTRE EL ÍNDICE Y SU LÁMINA
En «Seis clústeres de solución», el 04 se llama «Mover la palanca antes del siniestro», pero su lámina se titula «Reducir el gasto en siniestros»; el 03 es «Entrar en las dinámicas sociales colectivas» y su lámina dice «…colectivas más orgánicas». Usa el mismo nombre en ambos lugares. Sugerencia: «Reducir el gasto en siniestros» y «Entrar en las dinámicas sociales colectivas».

9) DAVIPLATA VA SOLO EN «LO QUE NO FUNCIONÓ»
DaviPlata no es un caso de captura de valor: su cifra (COP 33.700 al año) es un precio y el producto ya no acepta nuevas solicitudes.
a. En «Vender en ecosistemas de terceros»:
   - quita la fila de DaviPlata;
   - cambia el encabezado a «4 CASOS REGISTRADOS · TODOS CON CIFRA DE CAPTURA DE VALOR» y renumera los casos 01–04;
   - quita del pie «DaviPlata (s. f.)» y la nota «Conversión a USD con TRM de 3.700 COP, aproximada».
b. En el índice «Seis clústeres de solución», cambia el número de casos con cifra del clúster 01 de 5 a 4 y ajusta los puntos de «Fuerza de la evidencia» si corresponde.
c. En «Lo que no funcionó», fila «Vender en la billetera sin demanda»:
   - deja el caso completo: «El seguro de vida de DaviPlata (Colombia), desde COP 33.700 al año (unos USD 9), ya no acepta nuevas solicitudes; no explicó por qué.»;
   - suma al pie «DaviPlata (s. f.) · Conversión con TRM de 3.700 COP, aproximada»;
   - mantén en «Qué evitar»: «Poner el seguro en la billetera sin medir uso ni renovación».

10) CASOS DE FUERA DE LA REGIÓN EN SECCIONES REGIONALES
a. En «Reducir el gasto en siniestros» (sección de mercados parecidos), 2 de 3 casos son de fuera (Vitality, Medical Mutual). Mantenlos, con el encabezado que ya dice «1 en la región · 2 referencias de fuera». En el índice «Seis clústeres», agrega «1 en la región» junto al conteo.
b. En «Cada momento, una táctica» predominan casos de India (IRCTC, UPI AutoPay, Aditya Birla, Digit) que no aparecen en los clústeres. Donde exista, reemplázalos por un caso LATAM del propio benchmark:
   - Contratar: Seguros Mundial en Nequi/Rappi.
   - Pagar: Justos (Pix Automático).
   - Usar: Sofía (México).
   - Reclamar: Quálitas (fotos) o Porto (WhatsApp).
   Deja máximo un caso de fuera por momento, etiquetado.

11) PUNTOS ESQUEMÁTICOS EN EL GRÁFICO (lámina «¿Por qué comparar a Perú con Colombia, Ecuador y México?»)
Argentina, Bolivia y Paraguay están ubicados «sin valor en la fuente». Quítalos del gráfico, o reemplázalos con su valor real de penetración (% del PBI, Swiss Re Sigma 2024) e IDH (PNUD). No dejes puntos colocados a ojo.

12) (La lámina «En Perú, la familia pesa más que el sistema» se rehízo aparte. No hacer nada.)

13) NOTAS DE TRABAJO Y ERRATAS VISIBLES
a. En «Recortar tiempos y costos operativos con IA», el bloque «VERIFICACIÓN · La aseguradora mexicana que trabaja con Palantir es GNP…» es una nota de trabajo: muévela a las notas del presentador y quítala de la lámina.
b. En «Cada momento, una táctica»: «El oneclick es fundamental» → «El cobro en un clic es clave». Revisa «Aparece donde ya está. Incluso la IA», que se entiende mal; propuesta: «Aparece donde ya ocurre la compra, incluso en la IA».
c. Pasa un corrector ortográfico a todo el deck (tildes, espacios dobles), salvo las láminas excluidas.

14) AFIRMACIÓN LEGAL SIN NORMA (lámina «Lo que nos limita», Consentimiento)
«Ninguna base armada con referidos es legal: basta un número que un cliente dicte» es una afirmación legal fuerte sin norma citada. Propuesta: «Un número que dicta un cliente no es consentimiento: llamar a referidos sin autorización previa expone a sanción (Ley 32323 y DS 016-2024-JUS).» Marca un comentario «VALIDAR CON LEGAL».
Además, en la lámina de Pacífico («Pacífico: primero el consentimiento, después la IA») se muestra su programa de embajadores y referidos. Agrega en esa lámina una línea que conecte las dos: «Captura el CUA primero, pero también crece por referidos: el mismo frente donde fue sancionado.» Solo si el punto 4 quedó verificado.

15) SIN SELLOS INTERNOS NI OLAS
No pongas sellos «USO INTERNO» ni etiquetas de «Ola» en ninguna lámina; si alguna los trae, quítalos. Los datos de RIMAC se citan como RIMAC (2026a, 2026b, 2026c o 2026d), que en la lámina de referencias ya aparecen como documentos no publicados.

16) TÍTULOS GENÉRICOS → TÍTULOS QUE DICEN EL HALLAZGO
Como en el resto del deck:
- «Seis clústeres de solución» (que pasa a tener cinco, ver punto 18) → «En mercados como Perú, el valor se captura donde ya ocurre el pago y en grupo».
- «Cinco clústeres en el horizonte» → «Donde la infraestructura está lista, el valor viene del siniestro digital y la IA del back».
- «Lo que no funcionó» → «Lo que falló forzó el canal en vez de seguir al cliente» (es su subtítulo actual; súbelo a título).
Las láminas de sección (portadas) y «Referencias» quedan como están.

17) DATOS QUE LA VERIFICACIÓN DE FUENTES CORRIGIÓ
a. TRIAGE: el ensayo es de Bélgica (Amberes), no de Países Bajos. Corrige «El ensayo TRIAGE (Países Bajos)» → «El ensayo TRIAGE (Bélgica)».
b. La Segunda: en el ranking de Todo Riesgo (dic. 2025, datos SSN) es 6.ª, con +49,22%, no 5.ª. Corrige donde diga «5.ª del ranking».
c. Seguros Bolívar: 39.589 productores y 52.222 ha son toda su cartera paramétrica (café, cacao y multicultivo, sept. 2024), no solo Café Seguro. Ajusta el texto: «su cartera paramétrica (incluye Café Seguro) protege a 39.589 productores».
d. Interseguro: el paso de 580 mil a unos 540 mil compara «clientes digitales» (Memoria 2022) con «clientes activos» (Memoria 2025, que reporta +5%). No sostiene que bajaron. Cambia la frase a una que no afirme caída, por ejemplo: «llegó a su meta digital dos años tarde», o deja un comentario «VERIFICAR» si quieres conservar la comparación.
e. Ping An: USD 4,46 mil millones (RMB 30.442 millones) en ventas con apoyo de IA en el 1T de 2026 está confirmado (Ping An, 2026). «Unos 500 servicios» no se pudo confirmar: quítalo o márcalo «VERIFICAR».
f. Papaya (8–15%): es una cifra declarada por la empresa. Agrega al pie «cifra declarada por la empresa», como ya se hace con Medical Mutual.
g. Quálitas, 53% de recuperación con GPS: no aparece en el informe anual ni en la AMIS. Déjalo con un comentario «VERIFICAR».
h. Desconfianza en la banca (4,3% y 14,8%): no se pudo verificar en el BCRP. Déjala con un comentario «VERIFICAR».

18) DOS CLÚSTERES SE FUSIONAN EN UNO
Los clústeres 05 «Crear funcionalidades que generen frecuencia» y 06 «Funcionalidades ad hoc para poblaciones específicas» pasan a ser uno solo: «Crear recurrencia que mueva otros KPIs». La lámina nueva se rehízo aparte y reemplaza a la de frecuencia; mueve la de poblaciones específicas a «Descartes».
a. En el índice «Seis clústeres de solución»: deja cinco filas. Borra la fila 06 y cambia la 05 a:
   - Nombre: «Crear recurrencia que mueva otros KPIs».
   - Bajada: «Que el cliente vuelva y que eso mueva la renovación, el riesgo o la llegada de clientes nuevos».
   - Casos con cifra: 4.
b. Donde el deck diga «seis clústeres» (agenda, portada de sección, notas), cámbialo a «cinco clústeres».
c. Avísame en el registro si alguna otra lámina cita el clúster «Funcionalidades ad hoc para poblaciones específicas».
```
