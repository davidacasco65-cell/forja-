# Forja Vikinga

Proyecto Android mínimo que incluye Forja en un WebView y un flujo de GitHub Actions para compilar un APK de depuración.

## Cómo obtener el APK desde GitHub
1. Sube el contenido de este proyecto a la raíz de tu repositorio `Forja-Vikinga` (incluida la carpeta oculta `.github`).
2. Abre la pestaña **Actions** del repositorio.
3. Selecciona **Construir APK de Forja** y pulsa **Run workflow**, o espera a que termine el flujo tras subir los archivos.
4. Abre la ejecución completada y descarga el artefacto `Forja-Vikinga-APK`.
5. Descomprime el artefacto en Android e instala `app-debug.apk`.

## Importante sobre APKs de las apps generadas
Este flujo compila **la aplicación Forja**. No convierte automáticamente cada HTML generado en un APK independiente. Para eso hace falta un servicio backend que empaquete cada HTML, gestione las compilaciones y proteja los tokens de GitHub/OpenRouter. No pongas tokens privados dentro del HTML o de la APK.

## Requisitos
GitHub Actions habilitado en el repositorio. La clave de OpenRouter se introduce dentro de Forja en el dispositivo.
