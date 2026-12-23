## Herramientas OSINT de antenas móviles y seguridad móvil

Revisión de las herramientas de las infografías «Cell Tower OSINT Tools»: qué existe, qué sigue funcional o mantenido y qué conviene descartar por abandonado o discontinuado.

## Índice

1. [Conceptos básicos](#1-conceptos-básicos) y [resumen general](#resumen-general)
2. [Antenas y cartografía celular](#2-antenas-y-cartografía-celular)
3. [Seguridad y detección móvil](#3-seguridad-y-detección-móvil)
4. [Qué usar según el objetivo](#4-qué-usar-según-el-objetivo)
5. [Uso desde España](#5-uso-desde-españa)
6. [Aviso legal](#6-aviso-legal)
7. [Fuentes](#7-fuentes)

---

### 1. Conceptos básicos

### 1.1 Cómo se identifica una celda

Una antena física (emplazamiento) suele tener varios sectores, y cada sector emite una o más celdas. Las bases de datos trabajan con celdas, identificadas por cuatro valores:

| Campo | Significado | Ejemplo |
|---|---|---|
| MCC | Código de país | 214 (España) |
| MNC | Código de operador | 07 (Movistar) |
| LAC / TAC | Área de localización (2G y 3G) o de seguimiento (4G y 5G) | Número asignado por el operador |
| CellID | Identificador de la celda dentro de la red | Número asignado por el operador |

Operadores principales en España: 214-01 (Vodafone), 214-03 (Orange), 214-04 (Yoigo) y 214-07 (Movistar).

En un Android propio con la depuración USB activa, los datos de la celda a la que está conectado pueden verse así (el formato de la salida cambia según la versión y el fabricante):

```bash
adb shell dumpsys telephony.registry | grep -i CellIdentity
```

### 1.2 Esquema: de la celda al mapa

```mermaid
flowchart LR
    A[Móvil conectado a una celda] --> B[MCC, MNC, LAC/TAC y CellID]
    B --> C[OpenCelliD<br/>consulta por API]
    B --> D[CellMapper<br/>mapa de sectores y bandas]
    C --> E[Posición estimada]
    D --> E
    E --> F[Contraste con Infoantenas<br/>y OpenStreetMap]
```

La posición que devuelven las bases colaborativas se calcula a partir de dónde se ha recibido la señal. Puede desviarse cientos de metros o más, sobre todo en zonas rurales o con pocas mediciones. Por eso conviene contrastarla con una segunda fuente.

### 1.3 Esquema: mapa de herramientas

```mermaid
flowchart TD
    R[Herramientas] --> A[Antenas y radio]
    R --> S[Seguridad móvil]
    A --> A1[Bases colaborativas<br/>OpenCelliD, CellMapper, OpenStreetMap]
    A --> A2[Registros de EE. UU.<br/>AntennaSearch, FCC ASR, FCC ULS]
    A --> A3[Referencia y APIs<br/>RadioReference, ITU, GSMA/CAMARA]
    S --> S1[Auditar apps<br/>MobSF]
    S --> S2[Analizar dispositivos<br/>MVT, iVerify, Lookout]
    S --> S3[Proteger<br/>GrapheneOS, Android Security]
    S --> S4[Documentación<br/>EFF SSD, Boletines]
```

---

### Resumen general

### Antenas y cartografía

| Herramienta | Tipo | Estado | Facilidad | Coste | Utilidad en España | Contraste |
|---|---|---|---|---|---|---|
| OpenCelliD | Base de datos + API | Funcional | Fácil | Gratis con clave | Alta | Sí |
| CellMapper | Mapa + app | Funcional | Muy fácil | Gratis (con premium) | Alta | Sí |
| AntennaSearch | Web | Limitado | Muy fácil | Gratis | Nula (EE. UU.) | Parcial |
| FCC ASR | Registro oficial | Funcional | Fácil (web) / Media (datos) | Gratis | Nula (EE. UU.) | Sí |
| FCC ULS | Registro oficial | Funcional | Media | Gratis | Nula (EE. UU.) | Sí |
| OpenStreetMap | Cartografía abierta | Funcional | Media | Gratis | Media | No |
| RadioReference | Base de radiofrecuencias | Limitado | Fácil | Gratis / API con premium | Baja | Sí |
| ITU | Organismo | Funcional | No es herramienta | — | Referencia | No |
| GSMA / CAMARA | APIs de operador | Funcional | Difícil | Según operador | Media | Sí |
| Ofcom Sitefinder | Registro oficial (Reino Unido) | **Discontinuado** | — | Gratis | Nula | No |

### Seguridad y detección

| Herramienta | Tipo | Estado | Facilidad | Requisitos | Coste | Contraste |
|---|---|---|---|---|---|---|
| Android Security | Función del sistema | Funcional | Muy fácil | Android actualizado | Incluido | No |
| GrapheneOS | Sistema operativo | Funcional | Media | Pixel compatible | Gratis | Sí |
| MobSF | Plataforma de análisis | Funcional | Fácil (estático) / Difícil (dinámico) | Docker | Gratis | Sí |
| iVerify | App comercial | Funcional | Muy fácil | iOS o Android | De pago (bajo en particulares) | Sí |
| Lookout | Plataforma empresarial | Funcional | Fácil (con licencia) | Contrato | Suscripción | No |
| Amnesty MVT | Forense en consola | Funcional | Media | Python, copia o adquisición | Gratis (licencia propia) | Sí |
| EFF SSD | Guía | Funcional | Muy fácil | Navegador | Gratis | No |
| Boletines de Android | Documentación | Funcional | Muy fácil | Navegador | Gratis | No |
| SnoopSnitch | Detección de IMSI catcher | **Sin mantenimiento desde 2023** | Difícil | Android rooteado, chip Qualcomm | Gratis | No |
| AIMSICD | Detección de IMSI catcher | **Abandonado** | Difícil | Android (experimental) | Gratis | No |

### Disponibilidad de código

| Situación | Herramientas |
|---|---|
| Código oficial y mantenido | GrapheneOS, MobSF, MVT, OpenStreetMap, CAMARA |
| Solo repositorios de terceros | OpenCelliD, FCC ASR, FCC ULS, RadioReference |
| Servicio o producto sin código localizado | CellMapper, AntennaSearch, iVerify, Lookout |
| Documentación u organismo | EFF SSD, Boletines de Android, ITU, Android Security |
| Código abandonado o sin mantenimiento | AIMSICD (GitHub), SnoopSnitch (fuera de GitHub) |
| Servicio discontinuado | Ofcom Sitefinder |

---

### 2. Antenas y cartografía celular

### 2.1 OpenCelliD

Base de datos abierta de celdas (MCC, MNC, LAC/TAC, CellID y posición estimada), gestionada por Unwired Labs.

- **Web:** <https://opencellid.org>
- **Repositorio de terceros:** <https://github.com/pipeworx-io/mcp-opencellid> (no afiliado)
- **Funciona:** sí.
- **Límites:** 1.000 créditos de API al día; cada fichero se puede descargar 2 veces al día; las exportaciones CSV solo cubren los últimos 18 meses.
- **Licencia de los datos:** CC BY-SA 4.0.

**Ejecución** (registro, clave en *API Access Tokens* y consulta):

```bash
export OCID_KEY="tu_clave"

# Posición de una celda (sustituye LAC y CELLID; 214 = España, 07 = Movistar)
curl -s "https://opencellid.org/cell/get?key=${OCID_KEY}&mcc=214&mnc=7&lac=LAC&cellid=CELLID&format=json"
```

Para la base completa o la de un país, introduce la clave en <https://opencellid.org/downloads.php>.

**Pegas:** la posición es una estimación a partir de mediciones, no la coordenada real del mástil.

**Cómo interpretar la respuesta:** además de latitud y longitud, el campo `range` indica el margen de incertidumbre en metros y `samples` el número de mediciones. Cuantas más mediciones y menor margen, más fiable es el dato. Una celda que no aparece no es necesariamente falsa: puede que nadie la haya medido.

### 2.2 CellMapper

Mapa colaborativo de cobertura 2G/3G/4G/5G con sectores y bandas.

- **Web:** <https://www.cellmapper.net>
- **Funciona:** sí. App para Android (versión 6.0.0 de diciembre de 2026) y también para iOS (exige iOS 26.2 o posterior).
- **Ejecución:** abrir la web y elegir país y operador; o instalar la app, conceder ubicación y teléfono, y recorrer la zona.
- **Exportación:** la app guarda tus mediciones en CSV (*Output to CSV*). No permite exportar las antenas y teselas del mapa.

**Pegas:** la calidad depende de cuánta gente haya medido la zona. Al contribuir se publican datos agregados.

### 2.3 AntennaSearch

Buscador de torres y antenas de EE. UU. por dirección.

- **Web:** <https://www.antennasearch.com>
- **Funciona:** como servicio web; no se ha probado en directo en esta revisión.
- **Ejecución:** escribir una dirección estadounidense.

**Pegas:** sin código abierto localizado, sin utilidad fuera de EE. UU. y con quejas de usuarios sobre su precisión. Contrastar con FCC ASR.

### 2.4 FCC ASR (Antenna Structure Registration)

Registro oficial de estructuras de antena de EE. UU.: propietario, coordenadas, altura y estado.

- **Repositorio de terceros:** <https://github.com/kchmck/scrape-fcc> (fecha y funcionamiento sin revisar)
- **Funciona:** sí, web oficial y descargas masivas.
- **Ejecución:**

```bash
# Archivo completo de registros de torres
curl -O https://data.fcc.gov/download/pub/uls/complete/r_tower.zip
unzip r_tower.zip -d asr/
```

Los ficheros vienen delimitados por `|`. La FCC publica las definiciones de campos.

**Pegas:** no incluye todas las torres; muchas estructuras están exentas de registro.

### 2.5 FCC ULS (Universal Licensing System)

Licencias inalámbricas de EE. UU.: titulares, indicativos, frecuencias y ubicaciones.

- **Descargas:** <https://www.fcc.gov/uls/transactions/daily-weekly>
- **Repositorio de terceros:** <https://github.com/gdubin/uls> (gema Ruby; fecha y funcionamiento sin revisar)
- **Funciona:** sí, con ficheros semanales completos y transacciones diarias.
- **Ejecución:** descargar el ZIP del servicio de radio que interese e importarlo en SQLite o PostgreSQL.

**Pegas:** ficheros grandes y modelo de datos con muchos tipos de registro.

### 2.6 OpenStreetMap

Cartografía abierta. Incluye mástiles de comunicaciones etiquetados por la comunidad.

- **Repositorios oficiales:** <https://github.com/openstreetmap>
- **Funciona:** sí.
- **Ejecución** con Overpass, antenas a 2 km de la Puerta del Sol:

```bash
curl -s -A "osint-antenas/1.0" https://overpass-api.de/api/interpreter \
  --data-urlencode 'data=[out:json][timeout:25];
(
  nwr["man_made"="mast"]["tower:type"="communication"](around:2000,40.4168,-3.7038);
  nwr["communication:mobile_phone"="yes"](around:2000,40.4168,-3.7038);
);
out center;'
```

También se puede pegar la consulta en <https://overpass-turbo.eu>.

**Pegas:** cobertura incompleta; no informa de celdas ni de bandas de forma sistemática.

### 2.7 RadioReference

Base de frecuencias y sistemas de radio (seguridad, emergencias, radio profesional). No es un mapa de telefonía móvil.

- **Web:** <https://www.radioreference.com>
- **Repositorio de terceros:** <https://github.com/InfoSecREDD/RadioRef-Export> (exporta a CSV; fecha y funcionamiento sin revisar)
- **Funciona:** sí. La consulta general es gratuita.
- **API:** la clave de desarrollador es gratuita, pero requiere aprobación y cada usuario final necesita suscripción premium.

**Pegas:** centrada sobre todo en Norteamérica.

### 2.8 ITU (Unión Internacional de Telecomunicaciones)

Organismo de la ONU. Sirve como referencia normativa (bandas, recomendaciones, códigos MCC/MNC), no como herramienta de mapeo.

- **GitHub institucional:** <https://github.com/International-Telecommunication-Union>

### 2.9 GSMA y CAMARA

GSMA es la asociación de operadores. Lo aprovechable para desarrollo es **CAMARA** (Linux Foundation) y el programa comercial **Open Gateway**.

- **Repositorios:** <https://github.com/camaraproject>
- **APIs de interés:** *SIM Swap*, *Number Verification*, *Location Verification*, *Device Roaming Status*.
- **Funciona:** sí. La versión conjunta *Sync26* se publicó en noviembre de 2026.
- **Ejecución:** leer las especificaciones OpenAPI es inmediato; consumir datos reales exige alta como desarrollador con un operador o agregador, y normalmente consentimiento del abonado.

**Pegas:** no sirve para OSINT anónimo de antenas.

### 2.10 Ofcom Sitefinder — descartado

Registro de estaciones base del Reino Unido que aparecía en la infografía. Los datos no se actualizan desde mayo de 2012 y Ofcom cerró la web en 2015, cuando los operadores dejaron de aportar datos. Solo sirve como histórico; no lo uses como fuente actual.

---

### 3. Seguridad y detección móvil

### 3.1 Android Security (funciones integradas)

- **Documentación:** <https://source.android.com/docs/security/features>
- **Ejecución:** en *Ajustes, después Seguridad y privacidad*: revisar Play Protect, actualizaciones y permisos.
- **Bastionado básico:** bloqueo de pantalla robusto, desactivar 2G si el móvil lo permite, revisar apps con permisos de accesibilidad y administración, y apagar la depuración USB cuando no se use.

### 3.2 GrapheneOS

Sistema Android bastionado y centrado en la privacidad.

- **Web:** <https://grapheneos.org> · **Repositorios:** <https://github.com/GrapheneOS>
- **Funciona:** sí; última versión localizada: 2026112700 (27 de noviembre de 2026).
- **Dispositivos:** Google Pixel compatibles (serie 6 en adelante). El soporte de modelos Motorola está anunciado para 2027. En Pixel 6 y 6 Pro queda solo soporte ampliado, así que no conviene comprarlos para esto.

**Ejecución** con el instalador web (<https://grapheneos.org/install/web>):

1. Activar *Desbloqueo OEM* en opciones de desarrollador. Evitar móviles de operadora, que pueden no permitirlo.
2. Arrancar en modo *Fastboot* y conectar por USB.
3. En un navegador basado en Chromium: *Unlock bootloader*, después *Download release*, después *Flash release*.
4. *Lock bootloader* y arrancar.

**Pegas:** el desbloqueo borra el móvil. Algunas apps bancarias pueden no funcionar.

### 3.3 MobSF (Mobile Security Framework)

Análisis estático y dinámico de apps Android, iOS y Windows.

- **Repositorio:** <https://github.com/MobSF/Mobile-Security-Framework-MobSF>
- **Funciona:** sí. Es la opción más rápida de poner en marcha.

```bash
docker pull opensecurity/mobile-security-framework-mobsf:latest
docker run -it --rm -p 127.0.0.1:8000:8000 \
  opensecurity/mobile-security-framework-mobsf:latest
```

Abrir <http://127.0.0.1:8000> (credenciales por defecto habituales: `mobsf` / `mobsf`) y arrastrar el APK o IPA.

Por API (la clave aparece en la sección de documentación de la API):

```bash
curl -F "file=@app.apk" http://127.0.0.1:8000/api/v1/upload \
  -H "Authorization: TU_API_KEY"
```

**Pegas:** el análisis dinámico necesita un emulador o dispositivo preparado. Con `--rm` los resultados se pierden al parar el contenedor.

**Qué revisar en el informe:** permisos excesivos, secretos incrustados en el código (claves y tokens), tráfico sin cifrar, validación de certificados, componentes exportados sin protección y dominios con los que se comunica la app. Cada hallazgo automático debe confirmarse a mano, porque hay falsos positivos.

### 3.4 iVerify

App de detección de compromisos, incluido software espía mercenario tipo Pegasus. La empresa **surgió como escisión de Trail of Bits**.

- **Web:** <https://iverify.io>
- **Funciona:** sí. *iVerify Basic* para particulares (0,99 € en la App Store europea consultada) e *iVerify Enterprise* para organizaciones.
- **Ejecución:** instalar, lanzar el escaneo y esperar unos minutos.

**Pegas:** código cerrado. Un resultado limpio no garantiza que el dispositivo no esté comprometido.

### 3.5 Lookout

Plataforma comercial de defensa contra amenazas móviles (MTD) para empresas.

- **Web:** <https://www.lookout.com>
- **Ejecución:** contrato, consola de administración y despliegue del agente, normalmente junto a un MDM.

**Pegas:** no es una herramienta de auditoría libre.

### 3.6 Amnesty MVT (Mobile Verification Toolkit)

Forense consentido de Android e iOS para buscar indicadores de compromiso.

- **Repositorio:** <https://github.com/mvt-project/mvt> · **Documentación:** <https://docs.mvt.re>
- **Funciona:** sí (versión 2026.11.2 en PyPI).
- **Cambio importante:** el análisis directo por ADB (`check-adb`) **se ha eliminado**. En Android se adquiere con **AndroidQF** y se analiza con `check-androidqf`.

**Esquema de un análisis:**

```mermaid
flowchart TD
    A[Consentimiento del titular] --> B{Sistema}
    B -->|iOS| C[Copia cifrada con idevicebackup2]
    C --> D[decrypt-backup y check-backup]
    B -->|Android| E[Adquisición con AndroidQF]
    E --> F[check-androidqf]
    D --> G[Comparación con indicadores de compromiso]
    F --> G
    G --> H{Coincidencias}
    H -->|Sí| I[Conservar evidencias y pedir ayuda experta]
    H -->|No| J[No descarta infección]
```

La copia de iOS se cifra porque así incluye más información útil para el análisis. Guarda la contraseña y protege las carpetas generadas: contienen datos personales.

Instalación en Kali o Debian:

```bash
sudo apt install -y pipx libusb-1.0-0 libimobiledevice-utils
pipx install mvt && pipx ensurepath
```

iOS:

```bash
idevicebackup2 -i backup encryption on
idevicebackup2 backup --full copia/
mvt-ios download-iocs
mvt-ios decrypt-backup -d descifrada/ copia/<UDID>
mvt-ios check-backup --output resultados/ descifrada/
```

Android:

```bash
# 1. Ejecutar AndroidQF con el móvil conectado y la depuración USB activa
# 2. Analizar la carpeta generada
mvt-android download-iocs
mvt-android check-androidqf --output resultados/ /ruta/adquisicion/
```

**Pegas:** requiere saber interpretar resultados. La ausencia de coincidencias no descarta una infección. La licencia **solo permite analizar datos con el consentimiento expreso de su titular**.

### 3.7 EFF Surveillance Self-Defense

Guía de autoprotección digital.

- **Web:** <https://ssd.eff.org>
- **Uso:** leer el escenario que corresponda y aplicar las recomendaciones. No es software.

### 3.8 Boletines de seguridad de Android

- **Web:** <https://source.android.com/docs/security/bulletin>
- **Uso:** comparar el nivel de parche del dispositivo con el último boletín.

```bash
adb shell getprop ro.build.version.security_patch
```

**Pegas:** cada fabricante publica sus parches a su ritmo y añade boletines propios.

### 3.9 SnoopSnitch y AIMSICD — descartadas

Las dos aparecían en la infografía como detección de estaciones base falsas (IMSI catchers), pero ninguna está mantenida:

- **SnoopSnitch** (SRLabs, GPL-3.0): el código no está en GitHub, sino en <https://opensource.srlabs.de/projects/snoopsnitch>. Sin mantenimiento desde octubre de 2023, exige Android rooteado con chip Qualcomm y su detección más precisa era hasta Android 7.
- **AIMSICD** (Android IMSI-Catcher Detector): repositorio en <https://github.com/CellularPrivacy/Android-IMSI-Catcher-Detector>, proyecto experimental en fase alfa y abandonado desde hace años.

Conclusión: no las instales esperando detección fiable hoy; quedan citadas solo para que conste por qué no están entre las recomendadas.

---

## 4. Qué usar según el objetivo

| Objetivo | Primera opción | Complemento |
|---|---|---|
| Localizar una celda conocida | OpenCelliD | CellMapper |
| Ver antenas de una zona en España | Infoantenas | CellMapper, OpenStreetMap |
| Investigar torres en EE. UU. | FCC ASR | FCC ULS |
| Auditar una app móvil | MobSF | — |
| Buscar software espía en un móvil | MVT | iVerify |
| Bastionar un móvil personal | GrapheneOS | EFF SSD |
| Comprobar parches | Boletines de Android | Android Security |
| Integrar APIs de operador | CAMARA | Open Gateway |

### Orden sugerido para montar un laboratorio

| Paso | Herramienta | Dificultad | Motivo |
|---|---|---|---|
| 1 | MobSF | Fácil | Un contenedor y listo |
| 2 | OpenCelliD | Fácil | Solo pide una clave |
| 3 | OpenStreetMap / Overpass | Media | Sin registro |
| 4 | MVT | Media | Necesita un dispositivo propio o consentido |
| 5 | GrapheneOS | Media | Necesita un Pixel dedicado |

---

### Esquema de decisión

```mermaid
flowchart TD
    Q{Qué necesitas} -->|Situar antenas| A{País}
    A -->|España| B[Infoantenas y CellMapper]
    A -->|EE. UU.| C[FCC ASR y ULS]
    A -->|Otro| D[OpenCelliD y OpenStreetMap]
    Q -->|Auditar una app| E[MobSF]
    Q -->|Sospecha de espionaje| F[MVT o iVerify]
    Q -->|Proteger el móvil| G[Parches, bastionado o GrapheneOS]
```

---

### 5. Uso desde España

- **MCC:** 214.
- **Infoantenas**, del ministerio competente en telecomunicaciones (no estaba en la lista original): <https://geoportal.minetur.gob.es/VCTEL/vcne.do>. Muestra estaciones de telefonía móvil, operadores, bandas y niveles de exposición. Es consulta en mapa; no se ha localizado una API oficial de descarga.
- FCC y AntennaSearch no aportan datos de España.

---

### 6. Aviso legal

Consultar registros públicos es distinto de interceptar comunicaciones. Analiza solo dispositivos y aplicaciones propios o con autorización expresa, y no emitas en bandas móviles sin licencia.

---

## 7. Fuentes

- [OpenCelliD: preguntas frecuentes](https://wiki.opencellid.org/docs/help/troubleshooting)
- [OpenCelliD: descargas](https://opencellid.org/downloads.php)
- [CellMapper: exportación de datos](https://cellmapper.freshdesk.com/support/solutions/articles/28000002032-is-possible-export-tower-and-tiles-data-on-map-)
- [CellMapper en App Store](https://apps.apple.com/us/app/cellmapper/id6761035253)
- [CellMapper en APKMirror](https://www.apkmirror.com/?p=3411327)
- [FCC: descargas ULS y ASR](https://www.fcc.gov/node/215180)
- [RadioReference: API](https://support.radioreference.com/hc/en-us/articles/18844460198932-Database-Web-Service-API)
- [CAMARA: versión Sync26](https://codilime.com/technology-radar/camara-network-apis/)
- [GrapheneOS: instalador web](https://grapheneos.org/install/web)
- [GrapheneOS en Wikipedia](https://en.wikipedia.org/wiki/GrapheneOS)
- [GrapheneOS: dispositivos Pixel (Swappa)](https://swappa.com/blog/?p=30874)
- [MobSF en Docker Hub](https://hub.docker.com/r/opensecurity/mobile-security-framework-mobsf)
- [iVerify Basic](https://iverify.io/blog/spyware-doesn-t-take-holidays)
- [iVerify y Trail of Bits (SecurityWeek)](https://www.securityweek.com/trail-of-bits-spinout-iverify-tackles-mercenary-spyware-threat/amp/)
- [MVT en PyPI](https://pypi.org/project/mvt)

- [MVT: metodología Android](https://docs.mvt.re/en/stable/android/methodology/)
- [Infoantenas (bandaancha.eu)](https://bandaancha.eu/articulos/como-saber-mapa-oficial-infoantenas-10174)
- [SnoopSnitch (SRLabs)](https://opensource.srlabs.de/projects/snoopsnitch)
- [AIMSICD en GitHub](https://github.com/CellularPrivacy/Android-IMSI-Catcher-Detector)

---

<http://www.hackingyseguridad.com/>
