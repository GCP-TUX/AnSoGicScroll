# Instalación vía APT (Linux)

## Elige el canal según tu versión de Ubuntu

| Versión de Ubuntu      | Canal      |
|------------------------|------------|
| 26.04 LTS (Resolute)   | `resolute` |
| 24.04 LTS (Noble)      | `stable`   |
| 22.04 LTS (Jammy)      | `jammy`    |

Reemplaza `CANAL` con el valor de la tabla:

```bash
# 1. Importar la clave GPG del repositorio
curl -fsSL https://gcp-tux.github.io/AnSoGicScroll/pubkey.gpg | \
    sudo gpg --dearmor --yes -o /usr/share/keyrings/ansogicscroll.gpg

# 2. Agregar el repositorio
echo "deb [signed-by=/usr/share/keyrings/ansogicscroll.gpg] \
https://gcp-tux.github.io/AnSoGicScroll CANAL main" | \
    sudo tee /etc/apt/sources.list.d/ansogicscroll.list

# 3. Instalar
sudo apt update
sudo apt install ansogicscroll
```

## Otras distribuciones basadas en Debian

Debian, Kali, Linux Mint, Pop!_OS, etc.: usa el canal de la versión de Ubuntu
en la que se basa tu distribución. Si `apt` reporta dependencias faltantes,
usa el AppImage (ver el [README](README.md#linux--any-distro-appimage)).
