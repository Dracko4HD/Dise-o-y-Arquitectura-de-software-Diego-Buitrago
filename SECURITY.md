# Seguridad de No me lavo app

Este documento resume las correcciones aplicadas tras el análisis SAST + DAST del 27 de noviembre de 2026 y lo que debes revisar antes de publicar la app.

## Antes de publicar (lista de verificación)

1. **Restringe la clave de Google Maps** en Google Cloud Console → APIs y servicios → Credenciales:
   - Restricción de aplicaciones: *Sitios web* → `http://localhost:3000/*` y `https://tu-dominio/*`.
   - Restricción de API: solo *Maps JavaScript API*, *Places API (New)* y *Routes API*.
   - Cuotas diarias por API y una **alerta de presupuesto** en Facturación.
2. Publica con `npm run build` y luego `npm start` (modo producción). **Nunca con `npm run dev`.**
3. Si usas un proxy (Cloud Run, Render, Nginx), define `TRUST_PROXY=1`.
4. Define `ADMIN_TOKEN` (al menos 24 caracteres aleatorios) si vas a moderar reportes.
5. Usa `NOMELAVO_DATA_DIR` para guardar los datos en un disco persistente y con copias de respaldo.

## Qué se corrigió

| ID | Problema | Corrección |
| --- | --- | --- |
| V1 | Cualquiera modificaba o borraba reglas y favoritos ajenos | Cada dispositivo tiene un identificador anónimo y secreto (cabecera `X-Device-Id`, generado en `src/utils/clientFallbackApi.ts`). El servidor guarda solo su hash y cada dato tiene dueño. `PATCH`/`DELETE` sobre datos ajenos responden 404 y sin identificador responden 401. |
| V2 | Inundar las listas borraba los datos de todos | Cuotas por dispositivo (20 favoritos, 10 reglas, 5 tokens, 5 reportes en revisión, 10 reportes al día) y topes globales que **rechazan** lo nuevo en vez de borrar lo existente. Límites por IP: 30 escrituras por minuto, 300 al día y 5 reportes cada 10 minutos. |
| V3 | `npm start`/`npm run dev` publicaban el código y los datos | Producción por defecto: solo `npm run dev` (bandera `--dev`) activa el modo desarrollo, que además escucha solo en `127.0.0.1` y bloquea el backend en Vite (`server.fs.deny`). Los datos se guardan fuera del proyecto (`~/.nomelavo-data`). |
| V4 | Reportes falsos visibles para todos al instante | Por defecto, un reporte nuevo solo lo ve su autor hasta que se verifica (`REPORTS_REQUIRE_MODERATION`). Moderación en `/api/v1/admin/reports` con `Authorization: Bearer <ADMIN_TOKEN>`. Los reportes en revisión caducan a las 72 h. |
| V5 | Favoritos globales visibles para todos | Cada dispositivo ve solo los suyos. |
| V6 | Fotos de 1.8 MB y lista sin paginar (~69 MB por consulta) | La app comprime la foto (máx. 1280 px, ~450 KB, sin metadatos GPS). El servidor verifica que sea una imagen real, la guarda como archivo aparte y la sirve por URL. `GET /reports` está paginado (20 por página) y las escrituras son asíncronas y atómicas. |
| V7 | Errores 500 con traza interna | Validación de tipos (`asTrimmedString`), límite de 60 caracteres en `locality` y un manejador de errores que responde JSON genérico. |
| V8 | Caché del clima sin límite y consultas externas sin límite | Caché de 500 entradas, coordenadas redondeadas a ~1 km y 120 lecturas externas por minuto por IP. |
| V9 | Clave de Google Maps pública | Es inevitable en Maps JS: protégela con las restricciones de la lista de arriba. |
| V10 | Sin encabezados de seguridad, `X-Powered-By` | CSP estricta con *nonce* en producción (recomendación de Google para Maps), `X-Frame-Options`, `nosniff`, `Referrer-Policy`, `Permissions-Policy`, HSTS y COOP. `CSP_MODE=report-only` sirve para diagnosticar. |
| V11 | Límite por IP compartido detrás de un proxy | Variable `TRUST_PROXY`. |
| V12 | XSS latente en `MapView`/`RadarView` | Se eliminaron esos componentes (y `HomeView`), que no se usaban. |
| V13 | Bomba zip en el KMZ del radar | `maxOutputLength` real al descomprimir y descarga máxima de 15 MB. |
| V14 | Datos de prueba en el repositorio | Se eliminó `.pluvia-data/` y se agregó a `.gitignore`. Las 4 alertas moderadas de `npm audit` están en `vite-plugin-pwa` (solo al compilar). La única "solución" de npm es bajar a la versión 1.1.0, lo que rompería la PWA; se acepta el riesgo hasta que salga una versión corregida. |

## Cambios que notarás

- Los favoritos y reglas de alerta ahora son **de cada dispositivo**. Los datos guardados con la versión anterior no tenían dueño y no se migran.
- Los reportes nuevos se ven como "En revisión (solo tú lo ves)" hasta que se moderan. Para mostrarlos a todos de inmediato: `REPORTS_REQUIRE_MODERATION=false`.

## Moderar reportes

```bash
# Ver la cola
curl -H "Authorization: Bearer $ADMIN_TOKEN" http://localhost:3000/api/v1/admin/reports
# Verificar o rechazar
curl -X POST -H "Authorization: Bearer $ADMIN_TOKEN" -H "Content-Type: application/json" \
  -d '{"status":"verificado"}' http://localhost:3000/api/v1/admin/reports/<id>/moderation
```

## Repetir las pruebas

`security/dast_retest.py` repite los ataques T1–T10 con un modelo víctima/atacante. **Úsalo solo sobre una copia local:** crea datos de prueba y alcanza los límites de peticiones.

```bash
npm run build && npm start          # en otra terminal
pip install requests
python security/dast_retest.py http://localhost:3000
```
