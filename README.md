# Premios del grupo

App de Android y página web que arma la entrega de premios del año de un grupo a partir del chat exportado. Todo se calcula en el dispositivo: el chat no se manda a ningún servidor.

## Qué hay en cada carpeta

| Carpeta / archivo | Para qué sirve |
|---|---|
| `www/` | La app en sí (HTML, fuentes, librerías). Es la misma para la web y para Android. |
| `www/config.js` | IDs de anuncios y links. GitHub lo reescribe al compilar con tus "Variables". |
| `www/privacidad.html` | Política de privacidad (Google Play pide el link). |
| `android/` | Proyecto nativo de Android generado con Capacitor 9 (target API 37). |
| `assets/` | Ícono y splash de origen. |
| `store/` | Ícono 512, gráfico destacado, capturas y textos para la ficha de Google Play. |
| `.github/workflows/build.yml` | Compila el AAB firmado + un APK de prueba y publica la web en GitHub Pages. |

## Compilar

No hace falta instalar Android Studio. Subí este proyecto a un repositorio de GitHub, cargá los Secrets de firma (están en `CLAVES-NO-COMPARTIR.txt`, que **no** va al repo) y GitHub compila solo en cada cambio. El AAB y el APK quedan en la pestaña **Actions → la última ejecución → Artifacts**.

### Secrets (Settings → Secrets and variables → Actions → Secrets)
- `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`

### Variables (misma pantalla → pestaña Variables)
| Variable | Ejemplo | Si no la cargás |
|---|---|---|
| `ADMOB_APP_ID` | `ca-app-pub-1234567890123456~1234567890` | Usa el ID de prueba de Google |
| `ADMOB_BANNER_ID` | `ca-app-pub-1234567890123456/1111111111` | Banner de prueba |
| `ADMOB_REWARDED_ID` | `ca-app-pub-1234567890123456/2222222222` | Video de prueba (y todos los anuncios en modo prueba) |
| `CONTACT_EMAIL` | `premiosdelgrupo@gmail.com` | La política de privacidad remite a la ficha de Play |
| `PLAY_PUBLISHED` | `true` | La web no muestra el botón "Bajala en Google Play" |
| `WEB_URL` | `https://tuusuario.github.io/premios-del-grupo/` | Se detecta sola |

## Compilar en tu compu (opcional)

```bash
npm ci
npx cap sync android
npx cap open android   # abre Android Studio
```
"# Premios" 
