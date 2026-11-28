# Caracterización del reto

## Contexto

El IES Marcos Zaragoza es un centro educativo con un claustro numeroso. Cada docente tiene derecho a un número limitado de días de asuntos propios durante el curso, y la dirección debe autorizarlos teniendo en cuenta las necesidades del centro.

## Situación actual

La gestión se realiza actualmente con documentos en papel:

- El profesor rellena un formulario y lo entrega a la dirección.
- La dirección revisa a mano si la fecha es válida y si hay otros compañeros ausentes ese día.
- El resultado se comunica de forma manual y los días restantes se anotan por separado.

## Problemas detectados

- Se pierde tiempo en rellenar, entregar y archivar los papeles.
- Los documentos pueden extraviarse o contener errores.
- Es difícil comprobar a simple vista cuántos docentes faltan un mismo día.
- No hay un registro único y actualizado de los días que le quedan a cada profesor.
- El profesor no sabe en qué estado está su solicitud hasta que se lo comunican.

## Necesidades del cliente

- Un medio sencillo para que el profesorado pida un día y consulte su estado.
- Un panel para que la dirección vea las solicitudes pendientes y las apruebe o rechace indicando el motivo.
- Una comprobación automática de las normas, para no tener que revisarlas manualmente.
- Un lugar centralizado donde guardar los datos del profesorado, los turnos y el calendario escolar.

## Usuarios del sistema

| Usuario | Qué necesita hacer |
|---|---|
| Profesor/a | Solicitar días, ver los que le quedan y seguir sus solicitudes |
| Dirección | Revisar solicitudes y aprobarlas o rechazarlas |
| Administrador | Cargar calendarios, turnos y datos del profesorado |

## Normas que debe controlar la aplicación

- La solicitud debe hacerse con al menos una semana de antelación.
- No puede haber más de ocho ausencias simultáneas: cuatro en turno de mañana y cuatro en turno de tarde.
- Hay fechas bloqueadas: los primeros y últimos días del curso, los días alrededor de Navidad y Semana Santa, y los periodos de exámenes o evaluaciones.

## Objetivos del proyecto

### Objetivo general

Digitalizar el proceso de solicitud y aprobación de los días moscosos.

### Objetivos específicos

- Permitir solicitar un día eligiéndolo en un calendario.
- Validar automáticamente si la fecha es posible.
- Mostrar a cada docente su saldo de días y el estado de sus peticiones.
- Facilitar a la dirección la resolución de solicitudes.
- Centralizar los datos del centro en una única aplicación.

## Requisitos no funcionales

- Que funcione en navegador, desde ordenador, tablet o móvil.
- Que sea fácil de usar, por ejemplo marcando en rojo los días no disponibles.
- Que proteja los datos personales del profesorado.