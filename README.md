# Registro del bebé

Aplicación web de un solo archivo para registrar las tomas de biberón, los cambios de pañal y las medidas (peso y altura) de un bebé desde el móvil. Funciona 100% en local: no hay servidor, cuenta ni sincronización, y los datos no salen del dispositivo.

## Qué hace

- **Biberón**: fecha, hora y mililitros, con atajos de 60 a 180 ml.
- **Pañal**: fecha, hora y tipo (pis, caca o ambos).
- **Comprobación de pañal**: marca si estaba limpio, para acotar la hora aproximada de la siguiente deposición.
- **Peso y altura**: registro de medidas en kg y cm, con uno o ambos valores.
- **Hoy**: mililitros del día, número de deposiciones y pis, tiempo transcurrido desde el último evento de cada tipo (en rojo si pasa de un umbral) y última medida.
- **Calendario**: vista mensual con mililitros y deposiciones de cada día, y detalle al tocar un día.
- **Estadísticas** (7 días, 30 días o todo):
  - total diario medio y rango
  - tomas por día
  - media por toma
  - intervalo medio general, diurno (07:00–22:00) y nocturno
  - deposiciones y pis totales y por día
- **Historial** paginado, con borrado de entradas.
- **Exportación a CSV**.
- Tema claro y oscuro automático según el sistema.

## Uso

1. Descarga o clona el repositorio.
2. Abre `index.html` en el navegador. No necesita compilación ni dependencias.

### Instalar en Android

1. Publica el archivo con GitHub Pages (Settings → Pages) o alójalo donde prefieras.
2. Abre la URL en Chrome.
3. Menú (⋮) → **Añadir a pantalla de inicio**.

## Almacenamiento de datos

Los eventos se guardan en el `localStorage` del navegador, bajo la clave `baby-tracker-events-v2`.

- Persisten al cerrar la app, reiniciar el móvil y actualizar el archivo.
- Están aislados por origen (URL) y por navegador: cada dispositivo y cada navegador tiene su propia copia.
- Se pierden si borras los datos del sitio, usas modo incógnito, cambias de navegador o desinstalas Chrome.
- No hay copia de seguridad automática. Exporta el CSV con regularidad.

## Exportación a CSV

El botón **Exportar CSV**, en la pestaña Historial, genera un archivo con separador `;`, UTF-8 con BOM (compatible con Excel y Google Sheets) y estas columnas:

```
fecha;hora;tipo;ml;panal_tipo;panal_limpio;peso_kg;altura_cm;nota
```

## Datos de ejemplo

La constante `HISTORICAL_DATA` del script permite precargar un registro. En la primera carga se importa a `localStorage` una sola vez, controlado por la clave `baby-tracker-historical-import-v1`. Para empezar de cero, déjala como `[]`.

## Estructura

Todo está en un único `index.html` con HTML, CSS y JavaScript sin frameworks. La tipografía (Manrope) se carga desde Google Fonts, con fuentes del sistema como alternativa.

## Limitaciones

- Sin sincronización entre dispositivos ni usuarios.
- Sin importación de CSV.
- Los intervalos de las estadísticas ignoran huecos superiores a 12 horas.

## Licencia

Elige la que prefieras (por ejemplo, MIT).
