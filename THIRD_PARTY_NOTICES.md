# Third-party notices

## PacketEvents

- Project: https://github.com/retrooper/packetevents
- Authors: retrooper and contributors
- License: **GPL-3.0** (https://www.gnu.org/licenses/gpl-3.0.html)
- Used for: the client-side shulker colliders and the fake-block packets

BlockBlocker requires the PacketEvents plugin to be installed on the server and uses its API. PacketEvents is **not**
bundled in the BlockBlocker jar (it was up to 1.2.0): it is a compile-time dependency only
(`com.github.retrooper:packetevents-spigot`, `compileOnly`), and the server's own packetevents plugin provides it at runtime.

This is a plain description, not legal advice.
