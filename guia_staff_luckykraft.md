Escrito por un humano, ordenado por Inteligencia Artificial.

# Guía del Staff — LuckyKraftNetwork

Guía rápida de **comandos**, **tiempos de sanción** y **pasos a seguir** según tu rango.

---

## 1. Qué puede hacer cada rango

- **Helper:** Atención al jugador, modo staff, invisibilidad, congelar jugadores, notas, revisar inventarios perdidos, investigar bloques/cofres, advertir, silenciar y expulsar.
- **Mod:** Todo lo de Helper + baneos temporales, retirar sanciones/advertencias, revertir destrozos (rollback), devolver inventarios y teletransportarse a jugadores.
- **Admin / Owner:** Todo lo de Mod + administración total del servidor.

---

## 2. Comandos de Moderación y Revisión

| Comando | Para qué sirve | Quién puede usarlo |
| :--- | :--- | :--- |
| `/staff` | Activa o desactiva tu **Modo Staff** (te da las herramientas en la barra). | Helper+ |
| `/vanish` | Te vuelve invisible ante los jugadores. | Helper+ |
| `/sc <mensaje>` | Envía un mensaje al **chat privado del staff** (también `/staffchat`). | Helper+ |
| `/player-list` | Abre un menú con todos los jugadores conectados y acciones rápidas. | Helper+ |
| `/freeze <jugador>` | Congela o descongela a un jugador para revisarlo. | Helper+ |
| `/freezechat <jugador> <mensaje>` | Habla por chat privado con el jugador congelado. | Helper+ |
| `/note add <jugador> false <nota>` | Guarda una nota sobre un jugador. | Helper+ |
| `/note list <jugador>` | Consulta las notas de un jugador. | Helper+ |
| `/tp <jugador>` / `/tphere <jugador>` | Ir hacia un jugador o traerlo hacia ti. | Mod+ |

### Herramientas que te da `/staff` en tu barra
- **Perla de Ender:** Clic derecho para ir a un jugador aleatorio.
- **Vara de Blaze:** Clic mirando a un jugador para congelarlo.
- **Cofre:** Clic mirando a un jugador para ver su inventario.
- **Cofre de Ender:** Clic mirando a un jugador para ver su enderchest.
- **Ojo de Ender:** Activa o desactiva tu invisibilidad (`/vanish`).
- **Poción:** Activa o desactiva visión nocturna.
- **Brújula:** Atraviesa el bloque o pared que estás mirando.

---

## 3. Comandos de Sanciones

> [!IMPORTANT]
> **Política actual (servidor nuevo):** Por ahora **evitaremos los bans permanentes** y daremos más oportunidades. Usa primero advertencias (`/warn`) o sanciones temporales (`/tempmute`, `/tempban`). Los bans permanentes solo se aplican en casos extremos con aprobación de **Admin/Owner**.

Puedes añadir **`-s`** al final de cualquier comando para que la sanción sea **silenciosa** (solo la ve el staff).

| Comando | Para qué sirve | Quién puede usarlo |
| :--- | :--- | :--- |
| `/warn <jugador> <razón>` | Advierte a un jugador. | Helper+ |
| `/tempmute <jugador> <tiempo> <razón>` | Silencia al jugador por un tiempo (ej. `15m`, `2h`, `1d`). | Helper+ |
| `/mute <jugador> <razón>` | Silencia de forma indefinida *(usar solo si es grave)*. | Helper+ |
| `/unmute <jugador>` | Quita el silencio *(Helper solo los suyos; Mod+ cualquiera)*. | Helper+ |
| `/kick <jugador> <razón>` | Expulsa al jugador del servidor. | Helper+ |
| `/tempban <jugador> <tiempo> <razón>` | Banea temporalmente al jugador (ej. `1d`, `3d`, `7d`). | Mod+ |
| `/unban <jugador>` | Quita el baneo *(Mod solo los suyos; Admin cualquiera)*. | Mod+ |
| `/unwarn <jugador\|id>` | Quita una advertencia activa. | Mod+ |
| `/history <jugador>` | Muestra el historial de sanciones de un jugador. | Helper+ |
| `/checkban <jugador>` / `/checkmute <jugador>` | Revisa si un jugador está baneado o silenciado. | Helper+ |
| `/dupeip <jugador>` | Revisa si un jugador tiene otras cuentas con la misma IP. | Helper+ |

### Tiempos recomendados para sanciones comunes

| Infracción | 1.ª vez | 2.ª vez | 3.ª vez |
| :--- | :--- | :--- | :--- |
| **Spam / Flood / Mayúsculas** | `/warn` | `/tempmute 15m` | `/tempmute 1h` |
| **Toxicidad leve / Faltas de respeto** | `/warn` | `/tempmute 30m` | `/tempmute 3h` |
| **Insultos graves / Acoso** | `/tempmute 2h` | `/tempmute 1d` | `/tempban 1d` |
| **Publicidad de otros servidores** | `/warn` o `/tempmute 1h` | `/tempmute 12h` | `/tempban 3d` |
| **Griefing / Robo** | `/warn` + revertir | `/tempban 1d` + revertir | `/tempban 3d` + revertir |
| **Hacks / Clientes ilegales** | `/tempban 3d` *(1d–2d si coopera)* | `/tempban 7d` | `/tempban 14d` |
| **Abuso de bugs / Duplicación** | `/tempban 2d` *(retirar ítems)* | `/tempban 7d` | `/tempban 14d` |
| **Granjas ilegales / Lag intencional** | `/warn` *(pedir apagarla)* | `/tempban 12h` | `/tempban 3d` |
| **Evasión de mute o ban (otra cuenta)** | `/tempban 1d` *(a la alt)* | `/tempban 3d` | `/tempban 7d` |

---

## 4. Comandos para Inventarios y Bloques

### Inventarios perdidos (`/axir`)
| Comando | Para qué sirve | Quién puede usarlo |
| :--- | :--- | :--- |
| `/axir <jugador>` | Abre el menú con copias de seguridad del inventario del jugador *(Helper solo puede ver; Mod+ puede restaurar o sacar ítems)*. | Helper+ *(ver)* / Mod+ *(restaurar)* |
| `/axir search <texto>` | Busca un ítem específico en los respaldos. | Helper+ |
| `/axir save <jugador>` | Guarda una copia manual del inventario actual. | Mod+ |

### Investigar y revertir bloques (`/co`)
| Comando | Para qué sirve | Quién puede usarlo |
| :--- | :--- | :--- |
| `/co i` | Activa o desactiva la inspección: haz clic en un bloque o cofre para ver quién lo tocó. | Helper+ |
| `/co l u:<jugador> t:<tiempo> r:<radio>` | Busca acciones de un jugador (ej. `/co l u:Steve t:2h r:15`). | Helper+ |
| `/co rb u:<jugador> t:<tiempo> r:<radio>` | Revierte los destrozos hechos por un jugador en esa zona y tiempo. | Mod+ |
| `/co rs u:<jugador> t:<tiempo> r:<radio>` | Rehace cambios si te equivocaste al usar `/co rb`. | Mod+ |

---

## 5. Pasos Rápidos en Casos Comunes

1. **Posible hacker:** Activa `/vanish` → obsérvalo → si es necesario usa `/freeze <jugador>` y háblale con `/freezechat <jugador> <mensaje>` (Discord: `https://discord.gg/vyj8eyEhfH`).
2. **Robo o griefing:** Usa `/co i` en la zona afectada para ver quién fue → si eres Mod+, usa `/co rb` para devolver la zona y sanciona según la tabla.
3. **Pérdida de inventario por bug:** Revisa `/axir <jugador>` para confirmar la pérdida y que un Mod+ lo restaure, dejando nota con `/note add <jugador> false <motivo>`.
