Welcome to the DyboOS wiki!

# Unorganized notes

* A scrollable-tiling Wayland compositor https://github.com/niri-wm/niri


## How to build new system

### Yocto
standard tool to construct a linux distribution, mais pas fiable et compliqué, pas maintenable dans le temps

### Debian
* Debian embarqué (Arnaud Ferraris)
* debos outil pour créer son propre système
* Mobian pour ARM/RISCV, fork limité à quelques paquets modifiés
* apertis, fork comlpet de Debian pour système emarqué. Professionnel
  * schéma de partitionnement A/B
  * déploiement distant
  * framework applicatif

### Buildroot
* Simplest solution
* https://bootlin.com/docs/

### SliTaz
* Distribution légère, support ARM
* https://www.slitaz.org/fr/about/
