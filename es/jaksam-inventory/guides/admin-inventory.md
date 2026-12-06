---
title: "Inventario de Admin (Omnipack)"
description: "Accede y gestiona el omnipack de admin, y configura permisos exclusivos para el omnipack"
icon: "warehouse"
---

Si ya tienes permisos de admin (puedes comprobarlo escribiendo `/inventory` dentro del juego), puedes abrir el omnipack simplemente abriendo tu inventario (F2) y luego presionando F1.

<Warning>
  Mover un ítem **AL** omnipack lo **eliminará**.
</Warning>

<Frame>
  ![Captura de pantalla del omnipack](/images/omnipack-screenshot.png)
</Frame>

## Acceso exclusivo al omnipack

Si quieres dar acceso **únicamente** al omnipack sin otorgar acceso al menú de admin y a los comandos, usa el permiso específico:

```bash
add_ace identifier.license:26240584e4v4ca31b22d247b8be6921a8d22j6m1 jaksam_inventory.omnipack allow # Otorga únicamente el permiso del omnipack
```

Con este permiso, el jugador podrá:

<CardGroup cols={2}>
  <Card title="Puede hacer" icon="check">
    Usar el omnipack (F1 en el inventario)
  </Card>

  <Card title="No puede hacer" icon="xmark">
    Abrir el menú de admin (`/inventory`)

    Usar comandos de admin (`/giveitem`, `/removeitem`, etc.)
  </Card>
</CardGroup>

## Acceso del staff a los inventarios de jugadores

Los moderadores pueden abrir los inventarios de otros jugadores sin el menú de administración. Dales el permiso específico:

```bash
add_ace group.moderator jaksam_inventory.openinventory allow # Solo /openinventory en inventarios de jugadores
```

Con este permiso, el jugador usa `/openinventory <id de servidor o identificador del personaje>` para abrir el inventario de un jugador, conectado o no, y mover sus objetos. El menú de administración, el omnipack, los almacenes, los maleteros y los demás tipos de inventario siguen bloqueados. Los administradores completos (`jaksam_inventory` o `jaksam`) ya lo incluyen, no hace falta cambiar nada.

## Acceso del staff a comandos sueltos

Estos comandos tienen su propio permiso, así puedes dar a un moderador un solo comando sin el menú de administración (`/inventory`, el propio menú de administración, sigue necesitando el permiso completo):

| Permiso | Comando |
|---|---|
| `jaksam_inventory.openinventory` | `/openinventory` (solo inventarios de jugadores) |
| `jaksam_inventory.giveitem` | `/giveitem` |
| `jaksam_inventory.removeitem` | `/removeitem` |
| `jaksam_inventory.clearinventory` | `/clearinventory` |
| `jaksam_inventory.omnipack` | el omnipack (F1 en el inventario) |

```bash
add_ace group.moderator jaksam_inventory.giveitem allow # Solo /giveitem
```

No hace falta nada más, tampoco el permiso `command.giveitem`. Un jugador sin el permiso recibe un aviso en el juego. Los administradores completos (`jaksam_inventory` o `jaksam`) ya los tienen todos.

<Note>
  Los nombres empiezan por el **Permiso ACE** configurado en **Ajustes** → **General** (`jaksam_inventory` si no lo cambiaste). Si lo cambiaste a `myinv`, los permisos pasan a ser `myinv.giveitem`, `myinv.openinventory` y así sucesivamente.
</Note>
