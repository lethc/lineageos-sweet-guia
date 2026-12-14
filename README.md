# LineageOS 23.2 en el Redmi Note 10 Pro (`sweet`): Yape sin root

Guía para instalar LineageOS en un Redmi Note 10 Pro y resolver el cierre de
**Yape** con el aviso **«Zygisk Detected by App»**, desde Linux.

> **Resultado (21 de noviembre de 2026):** con LineageOS `23.2-20261119`
> (Android 16) y Google Apps, **Yape 3.70.1 abrió y se mantuvo en pantalla, sin
> root y sin módulos**.
>
> Se probó en **un solo teléfono** (M2101K6G Global). La comprobación anotada fue
> que la app abre y no se cierra. Yape puede cambiar su detección en cualquier
> actualización, así que **no hay garantía** de que funcione en tu caso.

> [!WARNING]
> Instalar una ROM **borra todo el teléfono** y puede dejarlo sin arrancar si se
> flashea un archivo equivocado. Lee la guía completa antes de empezar y, si un
> paso falla, **no sigas**.

## Contenido

- [El problema](#el-problema)
- [Antes de empezar](#antes-de-empezar)
- [Descargas](#descargas)
- [Instalación](#instalación)
- [Configurar y probar Yape](#6-configurar-y-probar-yape)
- [Si algo falla](#si-algo-falla)
- [Volver a MIUI](#volver-a-miui)
- [Fuentes](#fuentes)

## El problema

El teléfono usaba **PixelOS 17**, otra ROM personalizada. Yape se cerraba a los
pocos segundos de abrirla con el aviso «Zygisk Detected by App», aunque no había
root instalado.

| Lo que se observó en PixelOS | |
| --- | --- |
| Compilaciones probadas | `20260920` y `20261111` |
| Versiones de Yape | 3.69.2 y 3.70.1 |
| Play Store | «Device is not certified» |
| Play Integrity | Solo `MEETS_BASIC_INTEGRITY` |
| Root | No se encontró `su`, Magisk ni paquetes de KernelSU, APatch o Zygisk |

Se probaron varios ajustes de suplantación (*spoofing*) de PixelOS, con distintos
perfiles de Pixel y con todo desactivado. **Yape se cerró en todos los casos.**

Al instalar LineageOS, Yape abrió sin tocar nada más. **No se sabe qué señal
exacta detectaba Yape.** Una explicación posible es que PixelOS imita datos de
otros dispositivos y eso dejaba valores contradictorios (el arranque indicaba
bootloader desbloqueado y las propiedades de Android, bloqueado), pero no se
demostró.

## Antes de empezar

### Comprueba que es tu teléfono

| Dato | Valor |
| --- | --- |
| Teléfono | Xiaomi Redmi Note 10 Pro |
| Nombre en código | `sweet` |
| Modelos que admite la wiki para esta guía | `M2101K6G`, `M2101K6R` |
| Modelo probado aquí | `M2101K6G` (Global) |

El modelo aparece en *Ajustes → Sobre el teléfono*. Las variantes de India tienen
[su propia página en la wiki](https://wiki.lineageos.org/devices/sweet/): no des
por hecho que estos pasos o el firmware te sirven.

### Prepara esto

- [ ] Copia de seguridad de fotos, archivos, WhatsApp y códigos 2FA. **Se borra
      todo el almacenamiento interno.**
- [ ] Acceso a tu número de teléfono: tendrás que volver a iniciar sesión en Yape.
- [ ] Llamadas, SMS y datos funcionando en el sistema de fábrica. Si allí no
      funcionan, en LineageOS tampoco.
- [ ] Cuentas de Google quitadas del teléfono, para evitar el bloqueo FRP.
- [ ] Bootloader desbloqueado (paso 1).
- [ ] Batería cargada y un buen cable USB.
- [ ] Unos 7 GB libres en el ordenador.

### Instala `adb` y `fastboot`

En Arch Linux:

```bash
sudo pacman -S android-tools android-udev
```

En otros sistemas, sigue la
[guía de adb y fastboot de LineageOS](https://wiki.lineageos.org/adb_fastboot_guide/).

En el teléfono, activa las opciones de desarrollador (toca varias veces la versión
de MIUI o el número de compilación) y la **Depuración USB**.

## Descargas

En Android no hay una «ISO»: la ROM es un archivo `.zip`.

| Archivo | Para qué | Dónde se descarga |
| --- | --- | --- |
| `lineage-23.2-AAAAMMDD-nightly-sweet-signed.zip` (≈1,4 GB) | La ROM | [download.lineageos.org](https://download.lineageos.org/devices/sweet) |
| `recovery.img` (128 MB) | Lineage Recovery | La misma página, **de la misma fecha que la ROM** |
| `miui_SWEETGlobal_V14.0.9.0.TKFMIXM_b774d114f4_13.0.zip` (≈4,1 GB) | Firmware base obligatorio (modelo Global) | [Servidor de Xiaomi](https://bn.d.miui.com/V14.0.9.0.TKFMIXM/miui_SWEETGlobal_V14.0.9.0.TKFMIXM_b774d114f4_13.0.zip), enlazado desde la [wiki](https://wiki.lineageos.org/devices/sweet/fw_update/variant1/) |
| `MindTheGapps-16.0.0-arm64-….zip` (≈524 MB) | Google Play, necesario para instalar Yape | [Releases de MindTheGapps](https://github.com/MindTheGapps/16.0.0-arm64/releases/latest), enlazado desde la [wiki](https://wiki.lineageos.org/gapps/) |

**Otras regiones** (EEA, Rusia, Turquía, Indonesia, Taiwán): necesitan su propio
firmware. Los enlaces están en la
[página de firmware](https://wiki.lineageos.org/devices/sweet/fw_update/variant1/).
Usar el de otra región puede dañar el teléfono.

### Sobre la versión de la ROM

LineageOS publica compilaciones nuevas cada semana y **retira las antiguas**. La
`20261119` que se usó aquí ya no estaba disponible el 14 de diciembre de 2026.
Descarga la más reciente y ten presente que **las compilaciones posteriores no se
han probado con esta guía**.

## Instalación

```text
1. Desbloquear bootloader → 2. Verificar → 3. Firmware → 4. Recovery → 5. ROM y GApps
```

### 1. Desbloquear el bootloader

> En la instalación documentada aquí el bootloader **ya estaba desbloqueado**.
> Este paso resume la
> [wiki de LineageOS](https://wiki.lineageos.org/devices/sweet/install/variant1/)
> y no se probó como parte de esta guía.

El desbloqueo oficial de Xiaomi **borra el teléfono** y requiere un ordenador con
**Windows 7 o posterior**.

1. [Crea una cuenta Mi](https://global.account.xiaomi.com/pass/register) y añade
   un número de teléfono.
2. Con una SIM puesta, activa las opciones de desarrollador.
3. En *Ajustes → Ajustes adicionales → Opciones de desarrollador → Estado de Mi
   Unlock*, vincula el teléfono a tu cuenta.
4. Descarga [Mi Unlock](https://en.miui.com/unlock/download_en.html), instala sus
   controladores y sigue las instrucciones.
5. Si pide esperar (hasta 30 días), espera y vuelve a intentarlo.

Después, vuelve a activar la depuración USB.

### 2. Verificar las descargas

Para la ROM y el recovery, compara con el SHA-256 que muestra la página de
descarga:

```bash
sha256sum lineage-23.2-*-nightly-sweet-signed.zip recovery.img
```

También puedes
[verificar la firma de la ROM](https://wiki.lineageos.org/verifying-builds/).

Si usas exactamente los mismos archivos que aquí, [`SHA256SUMS`](SHA256SUMS)
contiene sus sumas:

```bash
sha256sum --check --ignore-missing SHA256SUMS
```

### 3. Instalar el firmware V14.0.9.0

Aunque ya tengas otra ROM, no des por hecho que el firmware es el correcto.

```bash
unzip -q miui_SWEETGlobal_V14.0.9.0.TKFMIXM_b774d114f4_13.0.zip "firmware-update/*"
cd firmware-update
```

Entra en modo fastboot con este comando, o con el teléfono apagado manteniendo
**Volumen abajo + Encendido**:

```bash
adb reboot bootloader
```

Comprueba que el equipo aparece y que es `sweet`:

```bash
fastboot devices
fastboot getvar product
```

Flashea las particiones **en este orden**, revisando que cada una termine en
`OKAY`:

```bash
fastboot flash abl abl.elf
fastboot flash ablbak abl.elf
fastboot flash aop aop.mbn
fastboot flash aopbak aop.mbn
fastboot flash bluetooth BTFM.bin
fastboot flash cmnlib cmnlib.mbn
fastboot flash cmnlib64 cmnlib64.mbn
fastboot flash cmnlib64bak cmnlib64.mbn
fastboot flash cmnlibbak cmnlib.mbn
fastboot flash devcfg devcfg.mbn
fastboot flash devcfgbak devcfg.mbn
fastboot flash dsp dspso.bin
fastboot flash hyp hyp.mbn
fastboot flash hypbak hyp.mbn
fastboot flash imagefv imagefv.elf
fastboot flash imagefvbak imagefv.elf
fastboot flash keymaster km41.mbn
fastboot flash keymasterbak km41.mbn
fastboot flash logo logo.img
fastboot flash modem NON-HLOS.bin
fastboot flash qupfw qupv3fw.elf
fastboot flash qupfwbak qupv3fw.elf
fastboot flash storsec storsec.mbn
fastboot flash tz tz.mbn
fastboot flash tzbak tz.mbn
fastboot flash uefisecapp uefi_sec.mbn
fastboot flash uefisecappbak uefi_sec.mbn
fastboot flash xbl xbl.elf
fastboot flash xbl_config xbl_config.elf
fastboot flash xbl_configbak xbl_config.elf
fastboot flash xblbak xbl.elf
```

En el teléfono probado, `imagefvbak` respondió `No such partition`. Es la copia de
respaldo de `imagefv`, que sí se flasheó, y la instalación continuó sin problemas.
**Cualquier otro error: detente.**

La carpeta trae además `dtbo.img`, `vbmeta.img` y `vbmeta_system.img`. **No los
flashees**: no forman parte del procedimiento.

No reinicies todavía; sigue en fastboot.

### 4. Instalar Lineage Recovery

Desde la carpeta donde guardaste `recovery.img`:

```bash
fastboot flash recovery recovery.img
fastboot reboot recovery
```

Debe aparecer el **logo de LineageOS**. Si ves otro recovery, repite este paso.

### 5. Instalar LineageOS y Google Apps

> [!CAUTION]
> Aquí se borran todos los datos.

1. En el recovery: **Factory reset → Format data / factory reset** y confirma.
2. Vuelve al menú principal: **Apply update → Apply from ADB**.
3. Envía la ROM:

   ```bash
   adb -d sideload lineage-23.2-AAAAMMDD-nightly-sweet-signed.zip
   ```

4. **Sin reiniciar**, elige otra vez **Apply update → Apply from ADB** y envía
   Google Apps:

   ```bash
   adb -d sideload MindTheGapps-16.0.0-arm64-AAAAMMDD_HHMMSS.zip
   ```

   Si aparece *Signature verification failed*, elige **Yes**. Es normal en los
   complementos, pero **no** en la ROM.

5. **Reboot system now**. El primer arranque puede tardar hasta 15 minutos.

Google Apps **tiene que instalarse antes del primer arranque**. Es normal que
`adb` se quede en 47 % y muestre `adb: failed to read command: Success`.

### 6. Configurar y probar Yape

1. Completa la configuración inicial y entra en tu cuenta de Google.
2. Comprueba llamadas, SMS, datos móviles y Wi-Fi.
3. Instala Yape **desde Play Store** y ábrela.
4. Cuando termines, desactiva la depuración USB.

**No hace falta rootear.** En la instalación original se había preparado un kernel
con root y módulos de ocultación por si LineageOS no bastaba, pero **no se llegó a
usar** y por eso no forma parte de esta guía. Rootear podría volver a provocar la
detección, y LineageOS
[no da soporte al root](https://wiki.lineageos.org/devices/sweet/install/variant1/).

Recuerda que LineageOS no garantiza la
[integridad del dispositivo](https://wiki.lineageos.org/devices/sweet/variant1/#known-quirks):
algunas apps pueden negarse a funcionar.

## Si algo falla

| Problema | Qué hacer |
| --- | --- |
| `fastboot devices` no muestra nada | Cambia de cable o puerto (mejor USB 2.0). En Linux, revisa las reglas udev |
| `adb devices` muestra `unauthorized` en sideload | Ejecuta `adb kill-server` y vuelve a enviar |
| *Signature verification failed* con la ROM | El archivo está dañado o no es oficial: descárgalo de nuevo |
| El recovery no es el de LineageOS | Repite el paso 4 |
| No arranca después de instalar | Entra al recovery (**Volumen arriba + Encendido**), formatea los datos y repite el paso 5 |

## Volver a MIUI

Este procedimiento se usó en este mismo teléfono el 25 de octubre de 2026,
**antes** de instalar LineageOS. Con el firmware V14.0.9.0 ya puesto no se ha
repetido, así que comprueba el antirollback antes de seguir.

Paquete **Fastboot** oficial, modelo **Global** (≈7,1 GB):

- [`sweet_global_images_V14.0.8.0.TKFMIXM…tgz`](https://cdnorg.d.miui.com/V14.0.8.0.TKFMIXM/sweet_global_images_V14.0.8.0.TKFMIXM_20231016.0000.00_13.0_global_86d031c692.tgz)
- MD5: `86d031c6926ef5ae5296ef2e412c0156`

Extráelo, entra en su carpeta y compara el número del teléfono con el del paquete:

```bash
fastboot getvar anti
cat images/anti_version.txt
```

**Si el número del teléfono es mayor que el del paquete, no continúes.** Si no:

```bash
bash flash_all.sh
```

> [!CAUTION]
> `flash_all.sh` borra los datos. **No uses `flash_all_lock.sh` ni bloquees el
> bootloader** sin haber confirmado antes que MIUI oficial arranca: bloquearlo con
> software modificado o incompleto puede dejar el teléfono inutilizable.

## Fuentes

- [LineageOS Wiki: instalar en `sweet`](https://wiki.lineageos.org/devices/sweet/install/variant1/)
- [LineageOS Wiki: firmware de `sweet`](https://wiki.lineageos.org/devices/sweet/fw_update/variant1/)
- [LineageOS: descargas para `sweet`](https://download.lineageos.org/devices/sweet)
- [LineageOS Wiki: Google Apps](https://wiki.lineageos.org/gapps/)
- [MindTheGapps para Android 16 arm64](https://github.com/MindTheGapps/16.0.0-arm64)

Los pasos de instalación se adaptan de la
[wiki de LineageOS](https://github.com/LineageOS/lineage_wiki), publicada bajo
[CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/); esta guía se
comparte con la misma licencia. No incluye ROMs, firmware ni aplicaciones: cada
archivo se descarga de su origen.

Proyecto no oficial, sin relación con LineageOS, Xiaomi, Yape ni el BCP.
