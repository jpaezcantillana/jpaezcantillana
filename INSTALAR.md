# Cómo instalar este perfil de GitHub

Este paquete está preparado para el repositorio especial:

`https://github.com/jpaezcantillana/jpaezcantillana`

## 1. Reemplazar el README

1. Abre el repositorio de perfil.
2. Entra en `README.md` y selecciona Edit (el lápiz).
3. Reemplaza su contenido con el contenido del `README.md` de este paquete.
4. Guarda con **Commit changes**.

## 2. Activar la animación Snake

1. En el repositorio, crea la ruta `.github/workflows/` si todavía no existe.
2. Sube `snake.yml` dentro de esa carpeta.
3. Entra a **Settings → Actions → General**.
4. En **Workflow permissions**, permite que los workflows tengan acceso de lectura y escritura al repositorio (*Read and write permissions*).
5. Abre la pestaña **Actions**, selecciona **Update contribution snake** y pulsa **Run workflow**.
6. Al terminar correctamente, se creará/actualizará la rama `output` con las imágenes de la animación.

La animación Snake no aparecerá hasta que la primera ejecución del workflow termine correctamente.

## 3. Notas

- El banner, el texto animado, los iconos y las tarjetas estadísticas usan servicios externos; requieren conexión a Internet y pueden tener interrupciones o límites de uso.
- La tarjeta de racha muestra Total Contributions, Current Streak y Longest Streak; los valores se calculan desde los datos de GitHub y no se escriben manualmente.
- La sección de proyectos solo presenta NOVA-PDF como proyecto público destacado. Los demás temas se describen como áreas de exploración.
- Puedes cambiar o quitar cualquier sección del README cuando publiques nuevos proyectos.
