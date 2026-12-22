**Categoría:** [Ciberseguridad]

# El parche está aplicado. ¿Alguien cambió las llaves? La lección de NemesIIS para el cierre de año

**Meta descripción:** NemesIIS afecta a servidores web de Microsoft y el parche no invalida las claves robadas. Qué preguntar a su equipo o proveedor de TI antes del feriado.

## Introducción

Imagine que descubre que la cerradura de su oficina tenía un defecto. Llama al cerrajero, la repara y todos vuelven a trabajar. Pero nadie pregunta si, mientras la cerradura fallaba, alguien entró y sacó una copia de las llaves.

Eso es, en términos de negocio, lo que está pasando con NemesIIS, el nombre con el que se conoce a una falla crítica en servidores web de Microsoft (CVE-2026-142748). Microsoft publicó la corrección el 8 de diciembre de 2026 y la explotación comenzó casi de inmediato: al día siguiente, la agencia de ciberseguridad de Estados Unidos (CISA) ya la había incluido en su catálogo de vulnerabilidades explotadas. El 19 de diciembre, un medio especializado de Chile todavía señalaba estos ataques entre los temas que marcan el cierre de año en la región.

La noticia técnica es el parche. La noticia para un gerente es otra: aplicar el parche cierra la entrada, pero no deshace lo que alguien haya podido llevarse antes. Y esa diferencia llega justo cuando muchas empresas trabajan con equipos reducidos por las fiestas.

## Qué ocurre, en términos simples

La falla afecta a sitios y aplicaciones que funcionan sobre IIS, el servidor web de Windows, con versiones clásicas de ASP.NET. Es una tecnología habitual en portales de clientes, intranets y sistemas internos con varios años de uso. Permite que un atacante ejecute código en el servidor desde internet, sin usuario ni contraseña. Dos días después del primer parche, Microsoft publicó otra actualización de emergencia para una segunda falla de IIS, también explotada.

Lo particular es qué buscan los atacantes una vez dentro. Los análisis publicados describen intentos de obtener las **claves de máquina**: los códigos que el servidor usa para reconocer como legítimas las sesiones y los datos que recibe. Quien las tiene puede fabricar credenciales que el servidor aceptará como propias. La actualización no cambia esas claves.

Por eso Microsoft recomienda investigar los servidores que estuvieron expuestos sin parche y reemplazar las claves si se sospecha un compromiso. También se han documentado casos de ransomware posteriores a este tipo de intrusión.

No todas las empresas usan esta tecnología, y tenerla no significa haber sido atacado. Significa que hay una pregunta pendiente que conviene responder con evidencia.

## "Ya parchamos" responde solo una de tres preguntas

Cuando aparece una falla crítica, el comité suele recibir un mensaje breve: "ya está parchado". Es una buena noticia, pero incompleta. Hay tres preguntas distintas:

1. **¿Está cerrada la entrada?** Es lo que resuelve la actualización, siempre que se haya instalado en todos los servidores y se hayan reiniciado.
2. **¿Entró alguien antes de cerrarla?** Se responde revisando registros y buscando archivos, cuentas o tareas que nadie reconoce.
3. **¿Lo que pudo llevarse todavía sirve?** Claves, contraseñas de bases de datos y credenciales de servicio siguen siendo válidas hasta que alguien las cambia.

La mayoría de las organizaciones tiene un proceso razonable para la primera. Pocas tienen un responsable para la segunda y la tercera.

## Un ejemplo concreto

Piense en una cooperativa de ahorro con un portal de socios desarrollado hace ocho años y administrado por un proveedor. El proveedor instala la actualización el 14 de diciembre y envía un correo confirmándolo. Para la cooperativa, el tema está cerrado.

Pero el portal estuvo expuesto varios días mientras la falla ya se explotaba. Nadie revisó los registros de ese periodo. Las claves del servidor son las mismas desde que se instaló, y la contraseña de la base de datos de socios está guardada en un archivo de configuración de ese mismo equipo.

Quizá no pasó nada. El punto es que la cooperativa no lo sabe, y tampoco sabe que no lo sabe. El correo del proveedor respondió una pregunta y dejó dos abiertas.

La situación sería igual en una clínica con un portal de resultados, un retailer con un sistema de pedidos o una entidad pública con trámites en línea.

## Qué pedir esta semana

No necesita dominar el detalle técnico para dirigir esta conversación. Pida a su equipo o a su proveedor respuestas por escrito a estos puntos:

- **Inventario:** ¿tenemos servidores con IIS y ASP.NET clásico, propios o administrados por terceros? ¿Cuáles son visibles desde internet?
- **Corrección:** ¿se instalaron las dos actualizaciones de diciembre y se reinició cada servidor? ¿En qué fecha?
- **Ventana de exposición:** ¿cuántos días pasaron entre la publicación del parche y su instalación?
- **Revisión:** ¿se buscaron señales de intrusión en ese periodo? ¿Qué se revisó y quién lo hizo?
- **Llaves:** ¿se reemplazaron las claves de máquina, las contraseñas y las credenciales guardadas en los servidores que estuvieron expuestos?
- **Sistemas sin soporte:** si hay versiones antiguas de Windows Server para las que no existe corrección, ¿cuál es el plan para aislarlas o retirarlas?

Un detalle importante: el orden importa. Si hay indicios de intrusión, primero se conserva la evidencia y se elimina el acceso del atacante, y luego se cambian las claves. Cambiarlas con el intruso todavía dentro sirve de poco. Y restaurar un respaldo anterior puede devolver las claves antiguas.

## El feriado también es parte del riesgo

Entre Navidad y Año Nuevo se reduce el personal, se postergan reinicios y los proveedores atienden con turnos limitados. Conviene dejar resueltas tres cosas antes de salir: quién recibe las alertas, quién tiene autoridad para desconectar un sistema sin esperar aprobación y cómo se contacta al proveedor fuera de horario. Una hoja con nombres y teléfonos, probada con una llamada, vale más que un procedimiento extenso que nadie abrirá el 31 de diciembre.

## Dónde encajan ISO 27001 y la LOPDP

ISO 27001 ya contempla estas piezas: gestión de vulnerabilidades técnicas, gestión de claves, control de proveedores y respuesta a incidentes. El valor está en conectarlas, para que una falla crítica active las tres preguntas y no solo la instalación del parche.

Si la revisión confirma que hubo acceso a datos personales, entra en juego la LOPDP. La norma técnica de la SPDP sobre vulneraciones fija plazos cortos: cinco días para que el responsable notifique a la Superintendencia de Protección de Datos Personales y dos días para que el encargado avise al responsable. Revise hoy si el contrato con su proveedor de TI refleja esa obligación, porque sin ese aviso su empresa se enterará tarde.

## Cierre: cerrar la puerta y cambiar las llaves

La próxima falla crítica tendrá otro nombre. Lo que permanece es el hábito de preguntar no solo si se corrigió, sino qué pudo pasar antes y qué sigue siendo válido después. Eso es resiliencia: poder responder con evidencia y decidir con calma.

Si quiere saber cómo responde hoy su empresa ante una vulnerabilidad crítica, solicite el [diagnóstico gratuito de Protego Consulting](https://protego-consulting.com/contacto.html) o [escríbanos por WhatsApp](https://wa.me/593993355226). Le diremos con claridad qué está resuelto, qué falta y por dónde empezar.

**Fuentes:** Microsoft, [guía sobre las vulnerabilidades críticas de ASP.NET e IIS](https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/), 11 de diciembre de 2026; Sophos, [análisis de casos de ransomware vinculados a NemesIIS](https://www.sophos.com/en-us/blog/nemesiis-leads-to-multiple-strains-of-ransomware), diciembre de 2026; Cloud Security Alliance, [nota sobre el robo de claves de máquina](https://labs.cloudsecurityalliance.org/research/csa-research-note-nemesiis-machine-key-persistence-20261214/), 14 de diciembre de 2026; Revista Seguridad, [panorama de cierre de año en Chile y la región](https://revistaseguridad.cl/2026/12/19/cierre-de-ano-en-alerta-maxima-explotacion-de-servidores-windows-iis-brechas-en-el-estado-y-el-asedio-del-ransomware-marcan-la-agenda-en-chile-y-la-region/), 19 de diciembre de 2026; SPDP, [Resolución SPDP-SPD-2026-0040-R](https://spdp.gob.ec/wp-content/uploads/2026/10/SPDP-SPD-2026-0040-r.pdf). El ejemplo de la cooperativa es ilustrativo.

## Texto para LinkedIn

"Ya está parchado" responde solo una de las tres preguntas que importan.

Este mes se conoció NemesIIS, una falla crítica en servidores web de Microsoft. La corrección salió el 8 de diciembre, y los ataques empezaron casi de inmediato.

Lo que me interesa como consultor no es el parche. Es lo que el parche no hace: no cambia las claves que alguien pudo haber copiado antes.

Es como reparar la cerradura de la oficina sin preguntar si hay copias de la llave circulando.

Por eso sugiero pedir tres respuestas por escrito al equipo o al proveedor de TI:

¿Está cerrada la entrada en todos los servidores?

¿Alguien revisó si hubo accesos antes de cerrarla?

¿Se cambiaron las claves y contraseñas que estaban en esos equipos?

Piense en un portal de clientes administrado por un tercero. El correo que dice "actualización instalada" resuelve la primera pregunta. Las otras dos suelen quedarse sin dueño.

Y con el feriado encima, vale la pena dejar claro quién decide si hay que desconectar un sistema.

En el artículo comparto la lista completa de puntos para revisar. ¿Cómo lo manejan en su empresa? Los leo en comentarios.

#Ciberseguridad #ISO27001 #LOPDP #GestionDeRiesgos #Ecuador
