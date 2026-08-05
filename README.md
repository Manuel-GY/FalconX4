# FalconX4

Configuración del terminal **Falcon X4** (Windows Embedded Compact 7, CPU ARMv6)
para que arranque automáticamente en el navegador **ZKBrowser** (Zetakey) mostrando
el **Sistema de Inspecciones**.

- Página de inicio: `http://10.107.194.110/insp_pry/inspecciones_falcon/falcon.html`
  (IP utilizada en ASRS; si se usara otra URL, se cambia manualmente en `env.xml`)
- Navegador registrado en el Application Selector como **"Sistema de Inspecciones"**
- Barra de tareas y menú Inicio **habilitados** (acceso a Configuración)
- Se inicia solo al encender el equipo (Warm Boot / arranque en caliente)

---

## Contenido del repositorio

```
FalconX4/
├── README.md
└── ZKBrowserWCE7_armv6_20170907/
    ├── ZKBrowserWCE7_armv6_20170907.rar   (instalador original de Zetakey)
    └── ZKBrowserWCE7_armv6/               (carpeta lista para copiar al equipo)
        ├── Resources/
        ├── env.xml                        (preconfigurado: página de inicio + taskbar)
        ├── geoinfo.txt
        ├── geolocation.dll
        ├── icudt38l.dat.z
        ├── Zetakey-EULA.txt
        └── zk_browser.exe
```

La carpeta `ZKBrowserWCE7_armv6` se copia tal cual a la raíz de `\FlashDisk` (D:).
Descarga oficial: https://www.zetakey.com/download.php  →  "Windows CE 7 armv6 20170907"

---

## Instalación paso a paso

### 1. Copiar ZKBrowser al equipo

1. Conecta el Falcon X4 al PC con el cable USB. El equipo se detecta en modo
   **USB Mass Storage** (aparece como una memoria USB con varias particiones;
   la partición de datos es la que contiene la carpeta `FlashDisk`).
2. Copia la carpeta `ZKBrowserWCE7_armv6` completa a la raíz de `\FlashDisk` (D:).
   La ruta final del ejecutable debe ser:

   ```
   \FlashDisk\ZKBrowserWCE7_armv6_20170907\ZKBrowserWCE7_armv6\zk_browser.exe
   ```

3. Verifica que la carpeta quedó con todos los archivos (exe, dll, dat.z, Resources, env.xml).

### 2. Configurar `env.xml` (página de inicio y barra de tareas)

El archivo `ZKBrowserWCE7_armv6\env.xml` ya viene preconfigurado. Si necesitas
ajustarlo, edita estas líneas con un editor de texto (respetando `UTF-8`):

```xml
<env>
  <name>ZK_HOME_PAGE</name>
  <value>http://10.107.194.110/insp_pry/inspecciones_falcon/falcon.html</value>
</env>
<env>
  <name>ZK_SEARCH_URL</name>
  <value>http://10.107.194.110/insp_pry/inspecciones_falcon/falcon.html</value>
</env>
```

> `ZK_OPTION_SHOW_TASKBAR=1` mantiene la barra del navegador visible.
> `ZK_DEBUG_LOG=1` deja logs para diagnosticar si algo falla.

### 3. Registrar "Sistema de Inspecciones" en el Application Selector

En el propio equipo:

1. **Start (Inicio)** → **Control Panel (Panel de control)** → **DDU** → **Application Selector**.
2. Selecciona la primera línea de la lista y presiona el botón de edición.
3. Ingresa los valores:

   | Campo              | Valor |
   |--------------------|-------|
   | **Title**          | `Sistema de Inspecciones` |
   | **Executable**     | `\FlashDisk\ZKBrowserWCE7_armv6_20170907\ZKBrowserWCE7_armv6\zk_browser.exe` |
   | **Startup**        | ✅ marcado (arranca al encender) |
   | **Delay**          | `0` |

4. Presiona **Save / OK** para guardar.

### 4. Configurar fecha y hora

1. **Start** → **Control Panel** → **Date/Time**.
2. Ajusta fecha, hora y zona horaria.
3. **Apply / OK**.

### 5. Aplicar los cambios (Warm Boot)

Para que todo tome efecto sin perder los datos:

1. Presiona y mantén simultáneamente los botones **Yellow + Blue + ESC**.
2. Espera a que el equipo reinicie.
3. Al encender debe abrirse automáticamente el **Sistema de Inspecciones**.

---

## Notas sobre el registro (`regf.1` / `regf.2`)

- La persistencia del registro del equipo vive en los archivos `\FlashDisk\regf.1` y
  `\FlashDisk\regf.2` (formato binario **hive**).
- El arranque automático se controla con la clave **`AppSelLoad`**:
  - `AppSelLoad = 1` → el Application Selector arranca la app al encender.
  - Ambos archivos deben tener `AppSelLoad = 1` (si solo se edita uno, el otro lo pisa).
- **Recomendado:** hacer copia de seguridad antes de tocar estos archivos:
  `regf.1.backup` y `regf.2.backup`.
- No se recomienda editar el regf a mano; usa el Application Selector del equipo.

### Guardar la configuración en el dispositivo

La mayoría de los cambios de panel se guardan solos. Para forzar la persistencia
antes de apagar, usa **Suspend** y luego **Warm Boot** (Yellow + Blue + ESC).

---

## Tipos de reinicio del Falcon X4

| Tipo | Método | ¿Borra datos? |
|------|--------|----------------|
| **Warm Boot** | Yellow + Blue + ESC | No |
| **Cold Boot** | Botón SCAN (escondido tras la batería) + Reset | **SÍ, borra `\FlashDisk`** |

> ⚠️ **Advertencia:** A diferencia de lo que indica el manual, el **Cold Boot**
> **sí borra** la partición D: (`\FlashDisk`) completa. Solo úsalo si quieres
> volver al estado de fábrica. Después de un cold boot hay que repetir toda la
> instalación (pasos 1 a 5).

---

## Lista de verificación

- [ ] `zk_browser.exe` existe en `\FlashDisk\ZKBrowserWCE7_armv6_20170907\ZKBrowserWCE7_armv6\`
- [ ] `env.xml` tiene la URL del Sistema de Inspecciones en `ZK_HOME_PAGE`
- [ ] Application Selector: título `Sistema de Inspecciones`, Startup ✅, Delay `0`
- [ ] Barra de tareas y menú Inicio visibles tras el warm boot
- [ ] Fecha y hora correctas
- [ ] El equipo abre el Sistema de Inspecciones automáticamente al encender
