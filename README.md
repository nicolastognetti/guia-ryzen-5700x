# Guía de instalación — AMD Ryzen 7 5700X

Upgrade desde Ryzen 5 3600X en placa **MSI B450M MORTAR MAX**.

## Compatibilidad

| Componente | Detalle |
|---|---|
| CPU anterior | Ryzen 5 3600X (6 núcleos, AM4) |
| CPU nuevo | Ryzen 7 5700X (8 núcleos, AM4) — mismo socket |
| Placa base | MSI B450M MORTAR MAX |
| BIOS | AMI 2.G0 (13/05/2022) — ya soporta Ryzen 5000 |

El 5700X usa el mismo socket **AM4**: no hace falta cambiar placa, RAM ni disipador.
La BIOS 2.G0 es posterior a la v2F (AGESA 1.2.0.6c), así que ya reconoce el 5700X
sin actualizar nada.

## Preparación

1. Herramientas: destornillador Phillips, pasta térmica nueva, paño sin pelusa +
   alcohol isopropílico (>90%).
2. Descarga estática: toca una parte metálica del chasis antes de manipular el CPU
   (idealmente pulsera antiestática).
3. (Opcional) Actualizar la BIOS a la última versión con **M-Flash** desde un USB
   FAT32, mientras el 3600X aún funciona.

## Paso 1 — Apagar y desconectar

1. Apaga Windows normalmente.
2. Apaga el interruptor de la fuente (posición "0") y desenchufa el cable.
3. Pulsa el botón de encendido 5 s para descargar energía residual.
4. Acuesta la torre con la placa base hacia arriba.

## Paso 2 — Retirar el disipador

1. Desconecta el ventilador del conector **CPU_FAN**.
2. Suelta el disipador:
   - Stock AMD (Wraith): afloja los 4 tornillos en cruz, poco a poco.
   - Torre/clip: suelta la palanca o tornillos según modelo.
3. Si está pegado por la pasta seca, gíralo suavemente antes de levantarlo
   (no tires en seco: podrías arrancar el CPU del socket).

## Paso 3 — Quitar el Ryzen 3600X

1. Levanta la palanca metálica lateral del socket.
2. Toma el CPU por los bordes y levántalo recto. No toques los pines.
3. Guárdalo en caja antiestática o sobre espuma.

## Paso 4 — Instalar el Ryzen 5700X

1. Localiza el triángulo dorado de una esquina del CPU.
2. Alinéalo con el triángulo del socket.
3. Colócalo recto, sin presionar: debe caer por su propio peso y quedar plano.
   Si no entra, NO fuerces; revisa la orientación.
4. Baja la palanca del socket hasta fijarla bajo el gancho.

## Paso 5 — Pasta térmica y disipador

1. Limpia la pasta vieja del disipador con papel + isopropílico.
2. Aplica pasta nueva: un guisante en el centro del CPU.
3. Monta el disipador apretando en cruz/diagonal, poco a poco.
4. Reconecta el ventilador en **CPU_FAN** (imprescindible).

## Paso 6 — Primer arranque

1. Reconecta la corriente y enciende.
2. El primer arranque puede tardar más (entrenamiento de RAM). Espera 20-30 s
   aunque la pantalla esté negra.
3. Entra a la BIOS (tecla **Supr/Del**) y verifica que detecta el Ryzen 7 5700X.
4. Activa el perfil **A-XMP** para que la RAM corra a su velocidad nominal.
5. Guarda y sal (F10).

## Paso 7 — Verificar en Windows

```powershell
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
```

## Crítico

- Compatible, mismo socket, BIOS ya lista: no necesitas comprar nada más.
- No olvides: pasta térmica nueva y reconectar el ventilador en CPU_FAN.
- Manipula el CPU por los bordes, nunca por los pines.

## Fuentes

- MSI B450M MORTAR MAX — soporte/BIOS: https://www.msi.com/Motherboard/B450M-MORTAR-MAX/support
- FlashMyBoard — historial de BIOS: https://flashmyboard.com/mb/MSI_B450M_MORTAR_MAX
