---
title: "Switch vehicle lock"
description: "Cambia el bloqueo de un vehículo, revocando las llaves compartidas previamente por el dueño."
icon: "key"
---

Activar este evento (desde el lado cliente) cambiará la cerradura del vehículo con esa placa, como **Cambiar la cerradura** en la lista de llaves. Solo el dueño del coche puede hacerlo.

Todas las copias dejan de funcionar: las copias que dio el dueño (temporales y permanentes), los [objetos llave](/es/vehicles-keys/guides/keys-as-items) de esa placa y las copias hechas con el [programador de llaves](/es/vehicles-keys/guides/key-cloning). El dueño conserva su llave.

```lua Event
TriggerServerEvent("vehicles_keys:switchLock", plate)
```

### Parámetros

| Nombre    | Tipo de dato | Descripción                |
| ------- | --------- | ------------------------------ |
| `plate` | string    | La placa del vehículo          |
