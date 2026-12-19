# Temporizador Mailchimp: cómo insertar una cuenta atrás que funcione de verdad, cuánto cuesta y qué temporizador elegir (paso a paso, con planes y precios)

Para poner un temporizador en Mailchimp necesitas dos cosas: el código HTML de una cuenta atrás, generado con una herramienta externa, y un bloque Code del editor de Mailchimp donde pegarlo. No va en un bloque de imagen: si descargas el GIF del temporizador y lo subes como imagen a tu plantilla, se congela en el fotograma del momento de la subida y deja de contar. Antes de elegir herramienta hay además una decisión que condiciona todo: si tu cuenta atrás apunta a una fecha fija (una promo que termina el domingo) o es evergreen (una oferta de 48 horas desde que alguien se apunta a tu lista).

En esta guía repasamos las herramientas que funcionan con Mailchimp y los planes de Sendtric, un generador de temporizadores de cuenta atrás que la propia Mailchimp menciona en sus recursos oficiales junto a MotionMail y CountdownMail. Es también el caso con el detalle menos conocido de todo este mercado: su cuenta atrás evergreen «empieza al enviar el email» está reservada al plan Power, algo que conviene saber antes de registrarse.

> **La decisión en 30 segundos.** Para promos con fecha fija y volumen normal, el plan gratuito de Sendtric basta: 10.000 vistas al mes, sin marca de agua mientras no las superes, y cuenta atrás a fecha fija incluida. Si necesitas evergreen, Micro incluye las de «empieza al abrir» y Power las de «empieza al enviar» (el importe de Micro, Standard y Power hay que confirmarlo en su página de precios). Si solo quieres una cuenta atrás gratuita con fecha fija y sin registros complicados, CleverTimer es gratis sin límites. 👉 [Crear tu temporizador gratis en Sendtric](https://sendtric.com/?via=794S6q)

## Cómo funciona una cuenta atrás dentro de un email (y por qué el bloque Code es innegociable)

El temporizador no es un vídeo que vive dentro del correo. Es una tabla con una imagen alojada en el servidor de la herramienta. Cada vez que alguien abre el email, su cliente de correo pide esa imagen al servidor, que calcula el tiempo restante en ese instante y devuelve el GIF correspondiente. Ese mecanismo explica casi todos los consejos de este artículo.

Por eso el código va en un bloque Code, que existe tanto en el editor nuevo como en el antiguo de Mailchimp, y no en un bloque de imagen. Mailchimp elimina todo el JavaScript que encuentra en los bloques de código, pero el código de un temporizador es una tabla con una imagen y no lleva JavaScript, así que sobrevive sin problemas. La ayuda de Mailchimp no indica restricciones de plan para el bloque Code.

Lo mismo vale para las automatizaciones: los emails de un flow se diseñan con el mismo editor y aceptan bloque Code. Ten en cuenta los límites de tu plan: hasta 4 pasos por flow con Essentials o superior y hasta 200 con Standard o superior. Si tu serie de bienvenida necesita más pasos que eso, primero tendrás que subir de plan en Mailchimp.

## Comparativa de herramientas de temporizador para Mailchimp

Mailchimp lista varias herramientas de terceros en sus recursos, pero también advierte de sus contras: la configuración puede llevar más tiempo, puede haber problemas de compatibilidad con algún cliente de correo y la integración es menos fluida que una función nativa, con posible impacto en el seguimiento en tiempo real. Con esa advertencia sobre la mesa, esto es lo que cada una ofrece según sus datos verificados:

| Herramienta | Nivel gratuito | De pago | Fecha fija / evergreen | Detalles |
| --- | --- | --- | --- | --- |
| **Sendtric** | 10.000 vistas/mes, marca de agua solo si las superas | Por plan mensual de vistas | Fija en todos los planes; evergreen Micro+ y Power+ | 900+ fuentes desde Micro; analítica limitada en gratis |
| **CleverTimer** | Totalmente gratis, sin cuenta (email + código de 6 dígitos) | No tiene | Solo fecha fija | 4 estilos (Square, Solid, Arc, Split-Flap); alternativas para Apple Mail |
| **ClickTimer** | 10.000 impresiones/mes, sin marca de agua | 0,23 € por cada 10.000 impresiones, pago por uso, sin caducidad | Fija y evergreen; campañas y automatizaciones | 900+ fuentes, 50+ ajustes, editable tras el envío |
| **Kauntodaun** | Gratis sin etiqueta de contacto (cuenta desde cada apertura) | Plan Starter para contar por contacto | Fija; evergreen por contacto con `?rid=*\|UNIQID\|*` | Código con color de fondo en tabla para evitar bordes blancos |
| **MotionMail** | Cuenta gratuita | Funciones de pago, como traducción dinámica de idiomas | Fija, con tiempo real al abrir | 35+ idiomas, CDN global (página oficial de 2020: datos posiblemente desactualizados) |

Fíjate en que «gratis» significa algo distinto en cada una. CleverTimer es gratis sin más, pero solo admite fecha fija. ClickTimer regala 10.000 impresiones al mes y luego cobra por uso. Kauntodaun es gratis hasta que quieres que el plazo sea individual por contacto. Esa diferencia es exactamente la que decide tu compra, así que elige por ahí, no por el diseño.

## Los planes de Sendtric, uno por uno

Sendtric estructura sus planes por vistas mensuales. Estos son los límites y funciones que muestra su página de precios:

| Plan | Vistas al mes | Marca de agua | Temporizadores incluidos | Precio | Enlace |
| --- | --- | --- | --- | --- | --- |
| **Free** | 10.000 | Solo si superas las 10.000 | Fecha fija, colores, zona horaria, idioma, 1 fuente, enlaces | Gratis | [Crear cuenta gratis](https://sendtric.com/?via=794S6q) |
| **Micro** | 150.000 (1,8 M anuales) | Nunca | Lo anterior + 900+ fuentes, plantillas, etiquetas personalizadas, imágenes de fondo, **Start on Open (evergreen por apertura)** | Ver web oficial | [Ver precio de Micro](https://sendtric.com/pricing?via=794S6q) |
| **Standard** | 1.000.000 (12 M anuales) | Nunca | Lo anterior + estilos extra, motion timers, vertical, cuenta ascendente, imagen al expirar, fondos transparentes | Ver web oficial | [Ver precio de Standard](https://sendtric.com/pricing?via=794S6q) |
| **Power** | 5.000.000 (60 M anuales) | Nunca | Lo anterior + **Start on Email Send (evergreen desde el envío)**, eventos dinámicos, fallback para Apple Mail, enlaces dinámicos | Ver web oficial | [Ver precio de Power](https://sendtric.com/pricing?via=794S6q) |
| **Enterprise** | Hasta ilimitadas (solo anual) | Nunca | Lo anterior + fuentes de marca, temporizadores multilingües, dominios personalizados, subcuentas | Personalizado, desde 185 USD/mes con facturación anual | [Consultar Enterprise](https://sendtric.com/pricing?via=794S6q) |

Tres lecturas que no se ven a simple vista en esa tabla. Primera: el plan gratuito no tiene analítica; Micro y Standard guardan 6 meses de datos y Power el historial completo. Segunda: la marca de agua en gratis solo aparece al rebasar las 10.000 vistas mensuales, así que si tus aperturas rondan ese umbral conviene vigilarlo o pagar el siguiente nivel. Tercera: la función evergreen «empieza al enviar», la que usa la etiqueta de fecha de envío de Mailchimp, está en Power y Enterprise, no en Micro. El importe exacto de Micro, Standard y Power conviene confirmarlo en la página de precios antes de pagar; las promociones suelen tener fecha límite.

## Cómo insertar el temporizador en Mailchimp, paso a paso

1. **Genera el temporizador** en la herramienta con la fecha, la hora y la zona horaria del cierre. Si tu plantilla mide 600 px, deja el ancho en 600 o menos.
2. **Copia el código HTML completo.** La URL del temporizador por sí sola no basta para el bloque Code de Mailchimp.
3. **Abre tu campaña o plantilla** en el editor de Mailchimp y arrastra un bloque **Code** hasta donde quieras el temporizador, por ejemplo debajo de la cabecera y encima del botón de compra.
4. **Pega el código** en el menú del bloque, elimina el código de ejemplo si lo hay, y guarda.
5. **Comprueba en la vista previa** que la imagen aparece donde querías. Si el temporizador sale descentrado, puedes envolverlo en una tabla con `align="center"`.

Si quieres un temporizador con colores y tipografías de tu marca desde el plan gratuito, Sendtric permite ajustar color de fondo, etiquetas y dígitos, zona horaria e idioma también en Free; la fuente única es su principal límite en ese nivel. 👉 [Generar el código HTML del temporizador para Mailchimp en Sendtric](https://sendtric.com/?via=794S6q)

## ¿Fecha fija o evergreen? Elige por el tipo de campaña, no por el precio

Mailchimp distingue tres tipos de temporizador: los de vencimiento fijo, los dinámicos y personalizados, y los permanentes (evergreen) para automatizaciones. La diferencia práctica es esta.

**Fecha fija** significa que todos los destinatarios ven el mismo plazo: «termina el domingo a las 23:59». Cualquier plan de cualquier herramienta lo resuelve, incluido el gratuito de Sendtric. Es lo que necesitas para ventas flash, cierre de inscripciones a un webinar o promos de temporada.

**Evergreen desde el envío** significa que el plazo arranca cuando tú envías el email, lo cual encaja en automatizaciones. En Sendtric se configura con un temporizador de tipo «Dynamic or Start on Email Send»: el código acaba en `?to=` seguido de la etiqueta de fecha de envío más los segundos de duración. El ejemplo de su documentación para Mailchimp es `?to=*|DATE:U|*+86400`, donde 86.400 son los segundos de 24 horas. Si el código incluye `{UNIX TIMESTAMP}`, lo sustituyes por la etiqueta Unix de tu plataforma o por una fecha ISO 8601. Como vimos en la tabla, esta función requiere Power o Enterprise.

**Evergreen por contacto** significa que el plazo empieza con la primera apertura de cada persona, no con tu envío. Kauntodaun lo implementa añadiendo `?rid=*|UNIQID|*` a la URL de la imagen: con su plan gratuito, cada apertura reinicia el plazo (quien abre al día siguiente ve el tiempo completo otra vez); con su plan Starter, la primera apertura fija el inicio. En Sendtric, el equivalente «Start on Open» está disponible desde Micro. Un detalle de seguridad a propósito de etiquetas: usa `*|UNIQID|*` en lugar de `*|EMAIL|*`, para que la dirección de correo no acabe dentro de la URL de la imagen, y `*|URL:ETIQUETA|*` si el valor contiene símbolos.

La regla práctica: promo con fecha real y volumen moderado, plan gratuito con fecha fija. Serie de bienvenida con descuento de 24 o 48 horas, evergreen; si te basta que cuente desde cada apertura, Micro (Sendtric) o Kauntodaun con su enfoque por contacto; si necesitas que empiece exactamente al enviar y quieres además los fallback de Apple Mail, Power.

## Probar el temporizador antes de enviar (aquí está la trampa de los emails de prueba)

La vista previa del editor no sirve como prueba final. Usa el envío de prueba de Mailchimp y abre el mensaje en móvil y ordenador, preferiblemente con los clientes que usa tu público.

Ojo con esto si tu temporizador usa etiquetas de contacto: Mailchimp no rellena en los emails de prueba las etiquetas ligadas al público, así que un temporizador por contacto contará desde la apertura en la prueba aunque funcione bien en el envío real. La prueba de verdad consiste en crear un segmento con dos o tres direcciones tuyas, enviar de verdad y abrir cada email dos veces con unos minutos de diferencia: la segunda apertura debe mostrar menos tiempo. También puedes activar en la vista previa la opción de información merge en vivo, para ver las etiquetas sustituidas con los datos de un contacto.

Vuelve a abrir el mensaje después de la fecha límite y comprueba qué muestra. Y revisa que la landing de la oferta diga con claridad que la promo ha terminado; un temporizador que expira ante una página que sigue vendiendo es un problema tuyo, no de la herramienta.

## Los errores que congelan o estropean la cuenta atrás

**Subir el GIF a Mailchimp.** El más común. Si descargas el GIF y lo subes como imagen, el email apunta a la copia guardada en Mailchimp, congelada en el fotograma de la subida. El código HTML debe conservar la URL original de la herramienta.

**Apple Mail Privacy Protection.** Apple descarga las imágenes en segundo plano cuando llega el email, se abra o no. En un temporizador de fecha fija, la cuenta puede mostrarse desfasada; en uno por contacto, el plazo puede arrancar en la entrega. Ninguna herramienta lo evita por completo, aunque algunas (como CleverTimer con sus imágenes alternativas o Sendtric Power con su fallback para Apple Mail) ofrecen paliativos. La fecha escrita como texto normal es tu mejor seguro.

**Outlook.** Outlook para Microsoft 365, 2021 y 2024 reproduce los GIF solo si las animaciones de Windows están activadas; si no, muestra el primer fotograma. Por eso importa que la primera frame ya contenga tiempo restante, como hacen estos temporizadores.

**Código borrado.** Si el temporizador no se mueve, comprueba que el código está en un bloque Code y que Mailchimp no lo ha tratado como script. El código de estos temporizadores no lleva JavaScript y pasa el filtro; un temporizador casero con JS, no.

**Etiqueta sin sustituir.** Si la etiqueta de contacto llega vacía o sin reemplazar, el motor la ignora y cuenta desde ese momento. Es la razón del comportamiento raro en pruebas que vimos arriba.

## Dónde colocarlo y cómo diseñarlo (recomendaciones de la propia Mailchimp)

Mailchimp recomienda situar el temporizador en un lugar destacado: por encima del pliegue, cerca del CTA o en la cabecera del email. Usa colores contrastantes para que se lea de un vistazo, adapta el diseño al modo oscuro y apóyate en pruebas A/B y en los informes de la plataforma para afinar. Combinar el temporizador con una ventana emergente en la web refuerza la sensación de urgencia en los dos canales.

Dos detalles que mejoran el resultado más que cualquier ajuste estético. Primero, escribe la fecha límite también como texto junto a la oferta («Termina el domingo 29 de noviembre a las 23:59, hora de Madrid»): quien solo vea el primer fotograma o tenga las imágenes desactivadas seguirá sabiendo el plazo. Segundo, añade un texto alternativo útil a la imagen, como «Cuenta atrás hasta el cierre de inscripciones». Y una condición innegociable que Mailchimp señala: el temporizador debe respaldar una oferta con final real. Una cuenta atrás sobre un descuento que luego no expira solo te cuesta confianza.

## Qué temporizador elegir según tu caso

Ya con todo sobre la mesa, el reparto queda así:

- **Promo con fecha fija, menos de 10.000 aperturas al mes:** el plan gratuito de Sendtric cumple, sin marca de agua mientras no superes ese límite.
- **Fecha fija con volumen alto y presupuesto ajustado:** el pago por uso de ClickTimer (0,23 € por cada 10.000 impresiones tras las 10.000 gratis) puede salir más barato que una cuota fija; haz la cuenta con tus aperturas reales.
- **Evergreen por contacto sin pasar por el plan Power de Sendtric:** Kauntodaun con `?rid=*|UNIQID|*` y su plan Starter es el camino documentado; recuerda que en su versión gratuita el plazo se reinicia en cada apertura.
- **Evergreen desde el envío, con plantillas, fuentes de marca y personalización:** Sendtric Micro si te basta «empieza al abrir», Power si necesitas «empieza al enviar» y los fallback de Apple Mail.
- **Solo cuenta atrás gratuita con fecha fija y cero registro:** CleverTimer, gratis sin límites pero sin evergreen.

Antes de pagar, comprueba tres cosas: el número de vistas mensuales que realmente generan tus campañas (vistas ≈ aperturas), si el plan que necesitas incluye el tipo de temporizador que vas a usar (recuerda: Start on Email Send solo en Power y Enterprise) y el importe exacto en la página de precios oficial, porque las promociones tienen fecha límite y el precio de cada plan puede variar. 👉 [Comprobar los precios actuales de Sendtric antes de decidir](https://sendtric.com/pricing?via=794S6q)
