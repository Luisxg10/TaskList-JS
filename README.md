# TaskList JS

## Descripción
TaskList JS es una aplicación web sencilla para registrar y organizar tareas pendientes.

## Objetivo
Practicar JavaScript, control de versiones con Git y validación automática con GitHub Actions.

## Funcionalidades
- Agregar tareas.
- Marcar tareas como completadas.
- Eliminar tareas.
- Borrar todas las tareas completadas.
- Guardar las tareas en el navegador con `localStorage`.
- Ejecutar pruebas automáticas con Node.js.
- Filtrar tareas por estado y evitar duplicados.

## Herramientas
- HTML5 y CSS3.
- JavaScript.
- Node.js 22 o compatible con `node:test`.
- Git y GitHub.
- GitHub Actions.

## Cómo ejecutar la aplicación
1. Descarga o clona este repositorio.
2. Abre `index.html` en un navegador moderno.
3. Escribe una tarea y pulsa **Agregar**.

No es necesario instalar dependencias para usar la aplicación.

## Cómo ejecutar las pruebas
Instala Node.js 22 o una versión compatible. Desde la carpeta del proyecto ejecuta:

```bash
npm test
```

## Liberación y despliegue continuo (semana 2)

- **Versión inicial:** 1.0.0.
- **Versión publicada actualmente:** 1.0.2.
- **Actualización publicada:** 1.0.1; aclara el botón de limpieza y moderniza las acciones del flujo para quitar advertencias de runtime obsoleto.
- **Plataforma:** GitHub Pages, adecuada para esta aplicación estática porque utiliza HTML, CSS y JavaScript del lado del navegador y permite publicar sin servidor ni dependencias de ejecución.
- **URL pública:** https://luisxg10.github.io/TaskList-JS/.
- **Proceso:** cada cambio enviado a `main` ejecuta primero `npm test`. Solo si las pruebas pasan, GitHub Actions empaqueta `index.html`, `styles.css` y `app.js` y despliega el sitio. Las solicitudes de cambios ejecutan CI, pero no publican.
- **Configuración:** `.github/workflows/ci.yml`; no requiere secretos ni variables de configuración para esta aplicación.
- **Ejecución manual:** desde **Actions → Validación de TaskList JS → Run workflow**.

## Monitoreo (semana 3)

`.github/workflows/monitor.yml` consulta la URL pública cada hora y también admite ejecución manual. Registra código HTTP, tiempo hasta el primer byte y tiempo total; valida el título y formulario de la aplicación, y marca la ejecución como fallida si el sitio no responde, el contenido esperado falta o la respuesta tarda más de 3 segundos.

La entrega documenta la primera publicación, la actualización 1.0.1, las ejecuciones exitosas de Actions y las pruebas funcionales posteriores al despliegue.

### Historial de liberaciones

- **1.0.0:** primera publicación de TaskList JS con filtros, validación de duplicados y persistencia local.
- **1.0.1:** texto del botón más claro y mantenimiento del flujo CI/CD.


## Estructura
```text
TaskList_JS_Semana1/
├── .github/workflows/ci.yml
├── test/app.test.js
├── app.js
├── index.html
├── styles.css
├── package.json
├── .gitignore
└── README.md
```


## Evaluación de rendimiento (semana 3)

Se utilizó Lighthouse en modo escritorio sobre el sitio publicado, con tres ejecuciones antes (1.0.1) y tres después (1.0.2). Los resultados reportados son medianas de las tres corridas. También se repitió siete veces una carga de una lista de 1,000 tareas con medición de `DOMContentLoaded` en el navegador y se hizo una ráfaga de 20 solicitudes HTTP simultáneas.

| Métrica | Antes 1.0.1 | Después 1.0.2 | Lectura |
|---|---:|---:|---|
| Lighthouse | 100/100 | 100/100 | Sin cambio significativo |
| First Contentful Paint (FCP) | 254 ms | 250 ms | Diferencia pequeña, dentro de variación normal |
| Largest Contentful Paint (LCP) | 254 ms | 250 ms | Diferencia pequeña |
| Total Blocking Time (TBT) | 0 ms | 0 ms | Sin bloqueo medido |
| Solicitudes de red | 4 | 4 | Sin cambio |
| Mediana de lista de 1,000 tareas, DOMContentLoaded | 52.7 ms | 47.7 ms | 9.5% menos en estas muestras |

Las mediciones de listas grandes se traslapan (antes: 45.6–76.5 ms; después: 44.8–60.6 ms). Por tanto, la reducción de mediana es una mejora observada pequeña, no una garantía de mejora en todos los equipos. El control de concurrencia respondió a las 20 de 20 solicitudes con HTTP 200; el lote tardó 206.5 ms, p95 169.6 ms por solicitud. Estas pruebas tienen el alcance de una evaluación académica pequeña, no de una prueba de carga de producción.

La mejora aplicada en `app.js` filtra una vez, crea los elementos dentro de `DocumentFragment` y actualiza el DOM con una sola operación. Dos oportunidades futuras son virtualizar listas muy extensas y cambiar a IndexedDB con escrituras asíncronas si aumenta el volumen de datos. La evaluación usó [Lighthouse](https://github.com/GoogleChrome/lighthouse) en modo escritorio.
