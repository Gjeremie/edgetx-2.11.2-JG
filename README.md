**Version EdgeTX Queen Anne's Revenge" v2.12.0 (ATTENTION)  Officiel avec mes modif suivantes JG**

**BRANCHE acces rapide model menu**


- Modif vario pour avoir son continu quand sensor positif et haché quand négatif (et modif egalement plage vario pour aller de -100 a 100)

- Modif pour ajouter une fonction LUA pour acces rapide au menu de choix de modele
  

<br>
**Pour faire build edgetx:**

info tiré de : https://github.com/EdgeTX/edgetx/wiki/Building-radio-firmware-in-a-webbrowser-with-Gitpod <br>
options: https://github.com/EdgeTX/edgetx/wiki/Compilation-options <br> <br>


**CODE: <br>**

dans ma Fork EdgeTX:

cliquer sur code puis codespace pour create new code space <br>

laisser charger puis une fois dans le terminal (si ouvre pas terminal cliquer sur le + en haut barre terminal et New Terminal) taper les commandes: <br>




cmake -DPCB=X7 -DPCBREV=MT12 -DDEFAULT_MODE=2 -DCMAKE_BUILD_TYPE=Release /workspaces/edgetx-2.11.2-JG



make arm-none-eabi-configure



make -C arm-none-eabi -j$(nproc) firmware <br>



Mon firmware.bin perso doit etre sur la gauche dans le dossier : arm-none-eabi






