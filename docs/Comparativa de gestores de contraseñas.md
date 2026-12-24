# Comparativa de gestores de contraseñas

*Fecha: 15/12/2026*

Varios gestores de contraseñas son **open source**, y entre ellos están algunos de los más seguros. En seguridad, que el código sea abierto es una ventaja: cualquiera puede revisarlo, y no hace falta confiar a ciegas en lo que dice el fabricante.

## Cuadro comparativo

| | **Bitwarden** | **KeePassXC** | **Proton Pass** | **1Password** | **Dashlane** | **NordPass** | **LastPass** |
|---|---|---|---|---|---|---|---|
| **Open source** | ✅ Sí (clientes y servidor) | ✅ Sí (GPLv3) | ✅ Sí (clientes) | ❌ No | ❌ No | ❌ No | ❌ No |
| **Cifrado** | AES-256, clave derivada con PBKDF2 o Argon2id | AES-256 / ChaCha20, Argon2 | AES-256 (GCM), bcrypt | AES-256 + *Secret Key* de 128 bits | AES-256, Argon2 | XChaCha20, Argon2 | AES-256, PBKDF2 |
| **Zero-knowledge** (ni la empresa puede leer tu bóveda) | ✅ | ✅ (no hay servidor) | ✅ | ✅ | ✅ | ✅ | ✅ (en teoría) |
| **Auditorías externas** | Varias, públicas (Cure53 y otras), SOC 2 | Auditoría independiente publicada | Cure53 | Varias, públicas, SOC 2 | Sí | Cure53 | Sí |
| **Dónde se guardan los datos** | Nube o servidor propio | **Solo local** (un archivo .kdbx) | Nube (Suiza) | Nube | Nube | Nube | Nube |
| **Servidor propio (self-hosting)** | ✅ (también con Vaultwarden) | No aplica | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Plan gratis** | ✅ Bastante completo | ✅ 100 % gratis | ✅ Limitado | ❌ Solo prueba | ❌ | ✅ Limitado | ✅ Muy limitado |
| **Precio aprox. del plan personal** | ~USD 10 al año | Gratis | ~USD 24–48 al año | ~USD 36 al año | ~USD 60 al año | ~USD 18–24 al año | ~USD 36 al año |
| **Plataformas** | Todas + extensiones | Windows, macOS, Linux (en móvil, apps compatibles como KeePassDX o Strongbox) | Todas + extensiones | Todas + extensiones | Todas + extensiones | Todas + extensiones | Todas + extensiones |
| **Passkeys** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Extras destacados** | Envíos cifrados (Send), equipos y familias | Sin depender de nadie; TOTP y SSH agent | Alias de email ilimitados (pago), integración con Proton Mail y VPN | Watchtower, *Travel Mode* | VPN incluida, monitoreo de filtraciones | Monitoreo de filtraciones | — |
| **Historial de incidentes** | Sin brechas de bóvedas conocidas | No aplica | Sin brechas conocidas | Sin brechas de bóvedas conocidas | Sin brechas graves conocidas | Sin brechas conocidas | ⚠️ **Brecha grave en 2022**: robaron copias cifradas de las bóvedas, y después se vincularon robos de criptomonedas a ese incidente |

> Los precios son aproximados y cambian seguido. Revisalos en el sitio oficial antes de contratar.

## Top 3 (criterio: seguro, open source y con opción gratuita)

### 🥇 1. Bitwarden
Es el que mejor combina seguridad, transparencia y precio. Es open source, tiene auditorías públicas, el plan gratis no limita la cantidad de contraseñas ni de dispositivos y el premium cuesta muy poco. Si querés control total, lo podés instalar en un servidor propio. **Es la mejor opción para casi cualquier persona.**

### 🥈 2. KeePassXC
Es el máximo en control: open source, gratis y **sin nube**. Tu bóveda es un archivo cifrado que guardás donde quieras. Como no hay servidor central, no hay un blanco que atacar. A cambio, la sincronización entre dispositivos y los backups corren por tu cuenta (por ejemplo, con Syncthing o tu propia nube). **Es ideal para usuarios técnicos o para quienes priorizan la privacidad.**

### 🥉 3. Proton Pass
Es open source, tiene sede en Suiza y fue auditado por Cure53. El plan gratis es usable, y el de pago agrega alias de email ilimitados, que sirven para no dar tu dirección real en cada sitio. **Es muy buena opción si ya usás Proton Mail o querés un gestor en la nube con buena privacidad.**

### Mención aparte: 1Password
Técnicamente es de los más sólidos: la *Secret Key* se combina con la contraseña maestra, así que aunque alguien robe los datos del servidor no puede atacarlos por fuerza bruta solo con tu contraseña. Además, es el más pulido en experiencia de uso. Queda fuera del top 3 porque **no es open source ni tiene plan gratuito**. Si esos dos puntos no te importan, es una alternativa excelente, sobre todo para familias y empresas.

## Qué evitaría
**LastPass.** No es tanto por el diseño del cifrado, sino por cómo manejó la brecha de 2022 y porque las bóvedas de usuarios con contraseñas maestras débiles o iteraciones de PBKDF2 bajas quedaron expuestas a ataques offline. Si lo usás, conviene migrar y **cambiar las contraseñas importantes**, no solo exportarlas.

## Consejos que importan más que el gestor que elijas
1. Usá una **contraseña maestra larga**, por ejemplo una frase de 4 a 6 palabras al azar.
2. Activá **2FA** en el gestor, idealmente con una llave física o una app TOTP en lugar de SMS.
3. Guardá el **kit de recuperación** offline, en papel o en un lugar seguro.
4. Hacé un **backup cifrado** de la bóveda de vez en cuando.
