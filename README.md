# Egislash ON SDK para Android

Repositorio Maven del SDK del participante de Egislash ON (versión 1.0.4). Es el mismo SDK que
corre en web e iOS: se ve y se mueve igual, y la marca, los colores y los textos salen de la consola.

Este repositorio trae todo lo que la app necesita, incluido el motor de Flutter de la versión exacta:
una URL de repositorio y una dependencia.

## Integración en 5 minutos

**1. Backend.** Crea la sesión con tu llave secreta. La respuesta trae `hostedLinkToken` (`st_…`):

```bash
curl -X POST https://<api>/identity/sessions \
  -H "Authorization: Bearer sk_…" -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" -d '{"flowId":"…"}'
```

La llave `sk_` vive solo en tu backend. La app recibe únicamente el `hostedLinkToken`.

**2. App.** En `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven("https://egislash.github.io/egislash-on-android")
    }
}
```

Y en el `build.gradle.kts` del módulo de la app (`minSdk` 24 o más):

```kotlin
dependencies {
    implementation("com.egislash:egislash-on-sdk:1.0.4")
}
```

El SDK trae binarios para `arm64-v8a`, `armeabi-v7a` y `x86_64`. Si tu app filtra ABIs
(`ndk { abiFilters += … }`), usa solo esas.

**3. Una línea.**

```kotlin
private val egislash = registerForActivityResult(EgislashOn.Contract()) { result ->
    if (result is EgislashOnResult.Completed) esperarWebhook(result.sessionId)
}
// …
egislash.launch(EgislashOnRequest(token = hostedLinkToken))

// Compose
val egislash = rememberLauncherForActivityResult(EgislashOn.Contract()) { result -> /* … */ }
```

Opcionales: `environment = EgislashOn.Environment.SANDBOX` (QA; por omisión `PRODUCTION`) y
`locale = Locale.forLanguageTag("en")` (por omisión, el idioma de la sesión o el del teléfono). En
lugar de `token` puedes pasar `link` con la liga completa (`https://…/?st=…`); el ambiente sale de su
origen y una liga de otro sitio se rechaza. La app nunca le pasa una URL del API al SDK.

Mientras no haya producción, las versiones publicadas traen solo sandbox y el valor por omisión
(`PRODUCTION`) usa sandbox. Cuando una versión traiga producción, ese mismo código pasa a producción.

## Permisos

El manifiesto del SDK declara lo que un flujo puede pedir; cada permiso se pide solo al llegar al
paso que lo usa. Si sabes que tus flujos nunca piden ubicación, quítala con `tools:node="remove"`.

| Permiso | Lo usa |
|---|---|
| `INTERNET` | Todo |
| `CAMERA` | Documento, prueba de vida, videoacuerdo |
| `RECORD_AUDIO` | Videoacuerdo |
| `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION` | Ubicación del dispositivo |

Mientras el SDK está abierto, su ventana no permite capturas ni grabación de pantalla (`FLAG_SECURE`).

## El resultado

Dice cómo terminó la visita, **nunca la decisión del trámite**: esa llega a tu backend por el
webhook `egislash.onboarding.v1.result`.

| `reason` (`EgislashOnResult.Failed`) | Qué pasó | Qué hacer |
|---|---|---|
| `EXPIRED` | La liga venció | Crear una sesión nueva |
| `OPENS_EXHAUSTED` | Se abrió más veces de las permitidas | Crear una sesión nueva |
| `COMPLETED` | Esa sesión ya terminó | Consultar el resultado por webhook |
| `CANCELLED` | La sesión se canceló | Crear una sesión nueva |
| `DEVICE_LOCKED` | La sesión vive en otro teléfono | Pedir que siga en ese teléfono |
| `SURFACE_NOT_ALLOWED` | La política no permite esta superficie | Revisar la política de la liga |
| `NOT_FOUND` | Token con otra forma, de otro sitio o inexistente | Revisar qué token se pasó |
| `NETWORK` | Sin conexión al abrir | Reintentar |
| `SDK_ERROR` | El SDK no pudo arrancar | Revisar la integración |

`Completed(sessionId)` es que la persona llegó al final; `Cancelled(sessionId?)`, que salió
(`sessionId` es `null` si la liga ni abrió).

## Verificar lo que descargas

Cada artefacto de Egislash (`com.egislash*`) y del espejo del motor trae su firma `.asc` junto a
los checksums de Maven. La firma es de la llave GPG de Egislash:

```
Huella: 1248 88EF 7C8F E2E6 519F  3D1A 4722 326A 3BEF 35A9
```

La pública está en este repositorio (`egislash-on-sdk.asc`):

```bash
gpg --import egislash-on-sdk.asc
gpg --verify egislash-on-sdk-1.0.4.aar.asc egislash-on-sdk-1.0.4.aar
```

## Versiones

| Versión | Estado |
|---|---|
| 1.0.3 | Funciona. Sin cambios para Android: acompaña a la 1.0.3 de iOS y Flutter (protección de pantalla). |
| 1.0.4 | Vigente. La cámara (documento y prueba de vida) toma los colores, la forma y los textos de la marca configurada en la consola, en el idioma de la sesión. |
| 1.0.2 | Funciona. Sin producción en el SDK, el valor por omisión (`production`) usa sandbox. |
| 1.0.1 | Funciona; pedir `production` (el valor por omisión) responde `failed(sdkError)` mientras no haya producción. |
| 1.0.0 | **Retirada: no usar.** La captura de documento abría una página equivocada. |

## Licencia

Uso sujeto al contrato con Egislash: ver `LICENSE`. Los componentes de código abierto que incluye
el SDK y sus licencias están en `THIRD-PARTY-NOTICES`.

Contacto: sdk@egislash.com
