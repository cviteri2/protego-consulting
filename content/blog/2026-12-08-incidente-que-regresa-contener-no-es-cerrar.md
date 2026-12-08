**Categoría:** [Ciberseguridad]

# Cuando el incidente regresa: por qué contener un ataque no es lo mismo que cerrarlo

**Meta descripción:** La web de la Asamblea Nacional sufrió un nuevo incidente un mes después del anterior. Qué separa contener un ataque de cerrarlo y cómo evitar que vuelva.

## Introducción

La noche del 4 de diciembre, el sitio web de la Asamblea Nacional de Ecuador mostró por un tiempo una pantalla con la palabra "HACKED" y la firma de un grupo que se identificó como Gothic Panda Enterprises. Luego el portal pasó a mostrar un mensaje de servicio no disponible. Según la prensa, el área de tecnología de la institución estaba revisando lo ocurrido, y hasta la publicación de esas notas no había un comunicado oficial con detalles.

El hecho llama la atención por el calendario. Exactamente un mes antes, el 4 de noviembre, la misma institución había confirmado un ataque contra su página web, informó que había sido contenido y anunció una investigación. Desde fuera no sabemos si ambos episodios tienen la misma causa, y no corresponde especular. Pero el patrón es conocido para cualquiera que haya acompañado incidentes en empresas: el problema "se resolvió" y, semanas después, vuelve.

Este artículo no trata de la Asamblea. Trata de una pregunta que cualquier gerente en Ecuador debería hacerse después de un incidente: ¿lo cerramos de verdad, o solo dejamos de verlo?

## Contener, erradicar, recuperar, aprender: cuatro cosas distintas

En la práctica, cuando algo falla, la presión es volver a operar. Se restaura el sitio, se cambia una contraseña, se bloquea una dirección IP y el tema sale de la agenda. Eso es **contención**: detener el daño visible. Es necesario, pero es solo el primer paso.

Cerrar un incidente de forma responsable implica tres cosas más:

- **Erradicar:** encontrar y eliminar la vía de entrada. Si el atacante entró por un plugin desactualizado, una cuenta administrativa compartida o un servidor que nadie recordaba, restaurar una copia de seguridad no resuelve nada: la puerta sigue abierta.
- **Recuperar con verificación:** volver a operar sabiendo que lo que se restauró está limpio, y con monitoreo reforzado durante las semanas siguientes.
- **Aprender:** documentar qué pasó, por qué no se detectó antes y qué se cambia. Sin esta parte, la organización repite el mismo incidente con distinta fecha.

ISO 27001 recoge esta lógica en sus controles de gestión de incidentes del Anexo A, que incluyen expresamente aprender de los incidentes y recolectar evidencia. No es un requisito de forma: es lo que convierte un mal día en una mejora real.

## Por qué los incidentes se repiten

Cuando un ataque vuelve, rara vez es mala suerte. Las causas más comunes que vemos son:

**Se restauró, pero no se corrigió.** El sitio se recupera desde un respaldo que contiene la misma vulnerabilidad. A veces el respaldo incluso contiene un acceso oculto que dejó el atacante.

**No se sabe por dónde entraron.** Sin registros de acceso suficientes, la investigación termina en "probablemente fue…". Y una hipótesis no corregida es una puerta abierta.

**El atacante ya conoce el camino.** Un sitio que fue vulnerado una vez queda en la lista de objetivos de quien lo atacó, y a veces de otros con quienes comparte información. El primer incidente es también una señal de que usted es un blanco accesible.

**Nadie es dueño del activo.** Muchos sitios web institucionales y corporativos los mantiene un proveedor externo, el área de comunicación los administra y tecnología los "apoya". Cuando todos son un poco responsables, nadie revisa actualizaciones, cuentas ni configuraciones.

**El cierre fue una reunión, no un informe.** Se acordaron mejoras verbalmente, pero nadie tiene la tarea asignada, la fecha ni el seguimiento.

## El sitio web también es un activo de negocio

Es frecuente que las empresas traten su página web como una pieza de marketing y no como un activo de información. Es un error. Un sitio comprometido puede servir para mostrar mensajes que dañan la reputación, distribuir software malicioso a sus clientes, robar datos de formularios de contacto o pago, o servir como punto de entrada a otros sistemas si comparte servidor o credenciales.

Para una clínica, una cooperativa, una aseguradora o un BPO, los formularios del sitio suelen recoger datos personales. Si esos datos se ven afectados, entran en juego las obligaciones de la Ley Orgánica de Protección de Datos Personales: medidas de seguridad adecuadas y gestión de vulneraciones, incluida la notificación cuando corresponda. Y un segundo incidente con la misma causa hace muy difícil sostener que se actuó con diligencia después del primero.

## Cinco preguntas para saber si su último incidente está realmente cerrado

Si su empresa tuvo un incidente en los últimos doce meses, por pequeño que haya sido, revise estas preguntas con su equipo o su proveedor:

1. **¿Sabemos con evidencia cuál fue la vía de entrada?** No "creemos", sino "lo vimos en los registros".
2. **¿Esa vía de entrada está cerrada en todos los sistemas donde existía?** Si el problema era un componente desactualizado, ¿se revisaron los demás sitios o servidores que lo usan?
3. **¿Se cambiaron todas las credenciales que pudieron verse expuestas?** Incluidas las de proveedores, paneles de administración y cuentas de servicio.
4. **¿Hay un informe escrito con acciones, responsables y fechas?** Y, sobre todo, ¿alguien verificó que esas acciones se cumplieron?
5. **¿Reforzamos el monitoreo después del incidente?** Las semanas posteriores son cuando un atacante que conoce el camino suele intentar volver.

Si alguna respuesta es "no sé", el incidente no está cerrado: está en pausa.

## Qué hacer esta semana

No hace falta un gran proyecto para mejorar. Tres acciones concretas y de bajo costo:

- **Asigne un dueño a cada activo expuesto a internet**, empezando por el sitio web, el correo y las redes sociales institucionales. Dueño significa una persona con nombre que responde por actualizaciones, accesos y respaldos.
- **Pida a su proveedor de hosting o desarrollo un informe simple**: versiones de software, cuentas con acceso administrativo, fecha del último respaldo verificado y si los registros de acceso están activos.
- **Agende una revisión posincidente** del último evento relevante, aunque haya pasado tiempo. Treinta minutos con las personas correctas suelen revelar la acción pendiente que nadie terminó.

La resiliencia no se mide por no tener incidentes, sino por no repetir el mismo dos veces. Las organizaciones que mejoran después de cada evento terminan siendo más difíciles de atacar y más fáciles de defender ante clientes y reguladores.

Si quiere una mirada externa sobre cómo su empresa gestiona incidentes y qué tan expuesto está su sitio web, solicite el [diagnóstico gratuito de Protego Consulting](https://protego-consulting.com/contacto.html) o escríbanos por WhatsApp. Le diremos con claridad qué está cerrado, qué sigue abierto y por dónde empezar.

**Fuentes:** Primicias, [«El sitio web de la Asamblea Nacional de Ecuador está inaccesible y muestra el mensaje 'Service Unavailable'»](https://www.primicias.ec/politica/asamblea-nacional-ecuador-pagina-web-probable-ataque-informatico-problemas-acceso-138716/), diciembre de 2026; Extra, [«¿Hackearon la página web de la Asamblea Nacional de Ecuador?»](https://www.extra.ec/noticia/ecuador/hackearon-pagina-web-asamblea-nacional-ecuador-169911.html), diciembre de 2026. Nota: la autoría del ataque y su alcance no están confirmados oficialmente.

## Texto para LinkedIn

Contener un ataque no es lo mismo que cerrarlo.

El 4 de diciembre la web de la Asamblea Nacional mostró un mensaje de "HACKED". Un mes antes, la misma institución había informado de otro ataque a su página, ya contenido. No sabemos si hay relación, y no voy a especular.

Pero el patrón lo he visto muchas veces en empresas: el sitio se restaura, el tema sale de la agenda y semanas después vuelve.

Casi siempre por las mismas razones:

Se restauró un respaldo con la misma vulnerabilidad.

Nadie pudo demostrar por dónde entraron, porque no había registros.

El sitio lo administraban tres áreas y un proveedor, y nadie era realmente dueño.

Una pregunta sencilla para su próximo comité: sobre el último incidente que tuvimos, ¿sabemos con evidencia cuál fue la vía de entrada y quién verificó que quedó cerrada?

Si la respuesta es "no sé", el incidente no está cerrado. Está en pausa.

En el artículo comparto cinco preguntas para revisarlo. ¿Cómo cierran ustedes un incidente? Los leo en comentarios.

#Ciberseguridad #ISO27001 #LOPDP #Ecuador #GestionDeIncidentes
