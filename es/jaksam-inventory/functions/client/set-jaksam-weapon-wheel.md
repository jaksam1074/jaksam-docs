---
title: "Set jaksam weapon wheel"
description: "Habilita o deshabilita la rueda de armas de jaksam en tiempo de ejecución."
icon: "circle-dot"
---

Habilita o deshabilita la rueda de armas de jaksam en tiempo de ejecución, para el jugador que la ejecuta. Útil cuando necesitas evitar que los jugadores cambien de arma mediante la rueda durante escenarios específicos (cutscenes, minijuegos, etc.).

<CodeGroup>

```lua Export
exports['jaksam_inventory']:setJaksamWeaponWheel(state)
```

```lua Example
-- Deshabilita la rueda de armas de jaksam durante una cutscene
exports['jaksam_inventory']:setJaksamWeaponWheel(false)
-- ... código de la cutscene ...
exports['jaksam_inventory']:setJaksamWeaponWheel(true) -- Vuelve a habilitarla después
```

</CodeGroup>

### Parámetros

| Nombre | Tipo de dato | Descripción |
| --- | --- | --- |
| `state` | boolean \| nil | Si es true, se habilita la rueda de armas de jaksam. Si es false, se deshabilita y se cierra de inmediato si está abierta. Si es nil, usa el estado interno actual |

### Valor de retorno

Ninguno.

## La rueda de armas de jaksam

La rueda funciona como la de GTA: los jugadores **mantienen TAB**, apuntan a un sector y sueltan para sacar esa arma a la mano. Una **pulsación corta** de TAB sigue mostrando la barra rápida.

- **Un sector por clase**: Pistolas, Subfusiles, Rifles, Escopetas, Francotiradores, Pesadas, Cuerpo a cuerpo, Arrojadizas. Usa la rueda del ratón o las flechas para cambiar entre las armas de una clase
- **El centro** muestra las balas del cargador sobre su tamaño real, la reserva que lleva el jugador, la durabilidad y los accesorios
- **Los puños** son la primera opción del sector Cuerpo a cuerpo: elegirlos guarda el arma
- Con la [rueda de uso rápido](/es/jaksam-inventory/guides/quick-use-wheel) activada, **Q** y **E** cambian a una segunda pestaña con comida, bebida y objetos de curación

Está **desactivada por defecto**. Actívala en `/inventory` → **Ajustes** → **Armas**:

| Opción | Por defecto | Qué hace |
|---|---|---|
| **Activar rueda de armas** | Desactivado | Los jugadores mantienen TAB para elegir un arma en la rueda |
| **Agrupar armas por clase, como en GTA** | Activado | Un sector por clase. Desactivado: un sector por arma |
| **Tiempo pulsado para abrir la rueda (milisegundos)** | 200 | Cuánto mantienen los jugadores la tecla antes de que se abra la rueda, de 100 a 1000. Una pulsación más corta muestra la barra rápida |

### Asignación de teclas

Los jugadores pueden cambiar las teclas en **Menú de pausa** → **Ajustes** → **Asignación de teclas** → **FiveM**:

- **Rueda de armas (mantener)**, TAB por defecto. La asignación tiene un nombre nuevo desde la versión 2.0: los jugadores que habían cambiado la antigua "Open Weapon Wheel (Test)" asignan la nueva una vez
- **Volver al arma anterior**, solo mientras la rueda está activada. No tiene tecla salvo que pongas `client.weaponWheel.quickSwapKey` en `jaksam_inventory_data/current_config.json`, por ejemplo `"x"`

<Note>
  `setJaksamWeaponWheel(false)` solo detiene la rueda de armas. Un jugador que asignó una tecla a la rueda de uso rápido todavía puede abrir esa.
</Note>
