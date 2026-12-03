# Pluton V — Control de Licencias (Desarrollos VR)

Edita el archivo licencias.json para bloquear o reactivar operadores a distancia:

- globalStatus: "active" (todos activos) o "blocked" (bloqueo general).
- lockedUnits: lista de números económicos bloqueados, ej. ["104", "208"].
- lockedDevices: lista de IDs de dispositivo bloqueados, ej. ["PV-0NK1-0SQ7"].
- expirations: fecha límite "AAAA-MM-DD" por unidad o ID, ej. {"208": "2026-12-31"}.
- contactWhatsApp: tu número con lada (sin + ni espacios), ej. "5215512345678".
- maxOfflineDays: días máximos permitidos sin internet antes de exigir verificación.
