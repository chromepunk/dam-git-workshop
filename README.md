# DAM Git Workshop — JavaScript Clicker

## Objetivo
Practicar Git y GitHub en parejas: ramas, commits, push, pull requests, revisión e integración. Abrir index.html en el navegador.

## Preparación
1. Un miembro crea un repositorio privado del equipo mediante Use this template. Invita al compañero y al profesor como colaboradores; deben aceptar.
2. Ambos clonan el repositorio del equipo (`git clone URL_DEL_EQUIPO`) y abren la carpeta en su IDE.
3. Cada alumno usa su propia cuenta y configura su identidad Git. Desde main actualizado (`git switch main`, `git pull`), A ejecuta `git switch -c alumno-a/felicitacion` y B `git switch -c alumno-b/reinicio`.

## Reparto
- A: mostrar una felicitación exactamente al alcanzar cinco puntos; ocultarla en otros valores.
- B: añadir un botón de reinicio que ponga puntuación y contador a cero y limpie el mensaje.
- Evitar editar las mismas líneas si es posible. Probar cada funcionalidad antes de subirla.

## Flujo individual
Guardar cambios, ejecutar `git status`, `git add` con los archivos modificados, `git commit -m "Descripción del cambio"` y `git push -u origin NOMBRE_DE_RAMA`.
En GitHub abrir Pull requests > New pull request: base main, compare rama propia. Describir cambios y pruebas. Solicitar revisión al compañero.
Cada compañero revisa Files changed, comenta una mejora concreta y publica la revisión. El autor responde y realiza un ajuste justificado en su misma rama; los nuevos commits actualizan la PR. Resolver conversaciones tras comprobar la corrección. Aprobar desde la cuenta del compañero.
Integrar una PR cada vez mediante Create a merge commit. Si la segunda tiene conflictos, actualizar su rama con main y resolverlos antes de integrar. Conservar las ramas hasta la evaluación. Ambos actualizan main con `git switch main` y `git pull`.

## Comprobación final
El contador aumenta al pulsar; la felicitación aparece a cinco y desaparece a seis; reiniciar pone el contador a cero y limpia el mensaje; volver a jugar funciona.

## Entrega
Enviar únicamente el enlace al repositorio privado del equipo, con acceso del profesor. Identificar integrantes y enlaces a las dos PR. No entregar ZIP.

## Evidencias de evaluación
Funcionalidad individual, calidad y comprensión del código, commits significativos, revisión del compañero, respuesta a observaciones e integración final. El número de commits no equivale a una nota. El profesor podrá solicitar una breve defensa individual.
