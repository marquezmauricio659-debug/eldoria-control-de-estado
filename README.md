# Eldoria · Control de estado

Aplicación local para registrar atributos, maná y fuentes de recursos de una escena de Eldoria.

## Abrir

Abrí `index.html` en un navegador moderno. No requiere instalación, servidor ni clave de API.

## Qué guarda

- Ficha de personajes con valor actual y máximo para Integridad, Postura, Energía y Maná.
- Generación de maná por hora; `0` significa que la fuente no genera y vacío significa que no está registrado.
- Fuentes separadas (por ejemplo, corazones, unidades de enjambre o entorno), con cantidad conocida, reserva y generación.
- Movimientos de gasto, generación y transferencia. La tasa por hora se prorratea por duración. El sistema rechaza gastos por encima del saldo.
- Movimientos estimados como pendientes, sin aplicar sus valores al saldo.
- Imagen de Ignis, condición de escena e historial reciente.
- Ficha compacta para copiar al chat y respaldo JSON para importar/exportar.

## Persistencia y límites

Los datos permanecen en el almacenamiento local del navegador y del dispositivo donde se abrió la aplicación. Exportá respaldos JSON con regularidad si vas a cambiar de equipo o navegador. No hay sincronización automática con ChatGPT ni con un servidor.

La aplicación no avanza el reloj ni calcula generación por sí sola: cada intervalo debe registrarse con su duración y tasa. No inventa costos ni lecturas faltantes. El historial queda en este navegador y los últimos 12 movimientos se incluyen en la ficha para continuar.

## Estado inicial

La ficha comienza en CH126 M11 con Ignis en 0/800 Ma, según el corte de campaña acordado. Los máximos de Bram aparecen como parámetros propuestos para evaluación; sus saldos actuales quedan sin cargar.

## Desarrollo

El proyecto empieza como un único HTML sin dependencias. La evolución puede separar módulos, agregar validación de recursos físicos, edición con auditoría de saldos, perfiles de criaturas y pruebas automatizadas cuando esas necesidades estén definidas.

Aún no se definió una licencia para reutilización del código.
