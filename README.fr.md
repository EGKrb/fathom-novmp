# fathom-novmp : NoVmp pour x64 et x86, sous Windows

[![CI](https://github.com/EGKrb/fathom-novmp/actions/workflows/ci.yml/badge.svg)](https://github.com/EGKrb/fathom-novmp/actions/workflows/ci.yml)
[![Licence](https://img.shields.io/badge/licence-GPL--3.0%20%2F%20BSD--3--Clause-blue)](#licences)

*[English](README.md) · Français*

[NoVmp](https://github.com/can1357/NoVmp) de Can Bölük dévirtualise les machines virtuelles de **VMProtect 3.0 – 3.5** en [VTIL](https://github.com/vtil-project/VTIL-Core) optimisé (Virtual-machine Translation Intermediate Language). NoVmp ne traite que les programmes x64 ; cette version le porte aussi en **x86** et le compile deux fois, `NoVmp.exe` (x64) et `NoVmp32.exe` (x86), chacun avec son `vtildump` (`vtildump.exe`, `vtildump32.exe`), qui affiche les routines VTIL en texte.

Ce dépôt est le dossier `novmp` de [Fathom](https://github.com/EGKrb/Fathom) (un débogueur basé sur x64dbg), seul. Il est développé dans Fathom, où la commande `novmp` d'ExtraCmds le pilote sur le programme débogué ; les exécutables fonctionnent aussi sans Fathom.

## Téléchargement

La [dernière release](https://github.com/EGKrb/fathom-novmp/releases/latest) contient `NoVmp.exe`, `vtildump.exe`, `NoVmp32.exe` et `vtildump32.exe` (il leur faut seulement Windows et le runtime Visual C++), et `SHA256SUMS`.

## Utilisation

```
NoVmp.exe   unpacked64.exe                 // toutes les entrées de VM trouvées dans l'image
NoVmp.exe   unpacked64.exe -vms 0x729B81   // seulement ces entrées (RVA du VMEnter)
NoVmp32.exe unpacked32.exe -vipbase 0      // x86 : la base du pointeur d'instruction virtuel
vtildump.exe vms\729b81.optimized.vtil     // une routine dévirtualisée, en texte
```

- NoVmp a besoin d'une image **décompressée**, ses sections à leurs adresses virtuelles (un dump du module en cours d'exécution). Dans Fathom, la commande `novmp` lit le module **en mémoire** (tel qu'il est, décompressé par le programme lui-même) et écrit un tel fichier.
- NoVmp trouve les entrées de VM (`jmp`/`call` vers un `push imm; call` dans une autre section exécutable), traduit chaque machine virtuelle en VTIL et l'optimise. Les routines sont enregistrées dans `vms\<rva>.premature.vtil` et `vms\<rva>.optimized.vtil`.
- Les images x64 (PE32+) vont à `NoVmp.exe`, les images x86 (PE32) à `NoVmp32.exe`.

Dans Fathom :

```
novmp                                 // le module de la sélection (sinon cip)
novmp protected.exe                   // un module par nom ou adresse
novmp protected.exe, 0x729B81         // seulement ces entrées de VM
novmp protected.exe, vipbase:0        // x86 : -vipbase
```

## Le portage x86

VTIL choisit son architecture native à la compilation (`_M_IX86`) : compilé en 32 bits, ses registres natifs, son pointeur de pile, sa taille de pointeur et son assembleur sont ceux du x86. Le code de NoVmp supposait le x64 partout ; [`vmprotect/native.hpp`](third_party/NoVmp/NoVmp/vmprotect/native.hpp) regroupe ce qui dépend de l'architecture, et le traducteur l'utilise partout :

- la taille d'un registre natif (4 ou 8 octets) dans la pile virtuelle : push et pop de la VM, tailles des opérandes des handlers, `pushfd` / `pushfq`, contexte sauvegardé à l'entrée de la VM (8 + 2 emplacements en x86 au lieu de 16 + 2) ;
- les registres natifs (`esp` / `rsp`, `eax` / `rax`...), le TEB (`fs:` / `gs:`), les en-têtes PE (PE32 / PE32+) ;
- les références de VMProtect à sa propre image : `mov r32, imm32` avec l'adresse relogée en x86 (le x64 utilise `lea` relatif à `rip`), le `mov` d'une constante relogée au lieu de `movabs` ;
- la base du pointeur d'instruction virtuel : VMProtect x64 lui ajoute 0x100000000 ; en x86 elle vaut 0 par défaut, et `-vipbase` en donne une autre ;
- l'émulateur, qui exécute nativement les blocs de déchiffrement de la VM pour calculer le pointeur d'instruction suivant : assembleur x86 dans la version 32 bits (`emulator/emulator.cpp`), vérifié par [`tests/emulator_test.cpp`](tests/emulator_test.cpp) sur des blocs aléatoires (registres, parties 8 / 16 bits, drapeaux) ;
- la génération de code x86 de VTIL dans `basic_block` (`vemit` assemblé avec l'assembleur x86).

Le portage x86 est compilé, son émulateur testé, et il **remonte VMProtect 3.0.9 x86** : sur l'échantillon devirtualizeme32, ses trois VM, enchaînées par leurs appels natifs, donnent 1054 instructions VTIL optimisées en 247, identiques à chaque exécution (les correctifs viennent de [vmpeel](https://github.com/EGKrb/vmpeel), listés dans [`third_party/FATHOM.md`](third_party/FATHOM.md)). Sur un programme protégé avec la **démo officielle de VMProtect 3.11** ([`tests/vmp_target.c`](tests/vmp_target.c), décompressé d'abord), NoVmp32 trouve les entrées de VM. Le traducteur x64 se comporte comme avant.

## Versions de VMProtect

NoVmp dévirtualise **VMProtect 3.0 – 3.5**. Les VM de **3.6 – 3.11** sont différentes : le contexte est sauvegardé à l'entrée de la VM par un mélange de `push r` et de `mov [rsp + off], r` (tous les registres ne sont pas empilés), le delta de relocation n'est plus chargé dans le bloc de push, et l'auto-référence est un `lea` d'une adresse absolue au lieu d'un `mov r, imm`. Ce NoVmp **détecte une entrée de VM 3.6 – 3.11 et le signale clairement** (au lieu d'une assertion au fond du traducteur sur un contexte faux). Traduire une VM 3.6 – 3.11 demande de retravailler l'analyse de l'entrée de VM, le modèle du contexte et l'analyse des handlers : travail en cours. `NOVMP_DEBUG_VMENTER=1` affiche le flux désobfusqué d'une entrée de VM. Une **vraie correction x86** en est sortie : en x86 le chargement de relocation est un simple `mov r32, imm32`, NoVmp exige donc maintenant que l'immédiat soit une adresse de l'image, alors qu'avant un `mov edi, 0` parasite pouvait être pris pour lui.

## Compilation

`build.ps1` (Visual Studio 2022, CMake, Ninja, git) compile `build\NoVmp.exe` et `vtildump.exe` (64 bits), puis `build32\NoVmp32.exe` et `vtildump32.exe` (32 bits ; `-Arch x64` ou `-Arch x86` n'en compile qu'un), à partir de [`third_party`](third_party/FATHOM.md). VTIL récupère Capstone et Keystone aux commits qu'il fixe, et linux-pe est récupéré au commit de NoVmp (SHA-256 fixé) ; la version 32 bits réutilise les sources récupérées par la version 64 bits. `emulator_test.exe` est compilé avec chacune.

```
powershell -ExecutionPolicy Bypass -File build.ps1
build\emulator_test.exe
build32\emulator_test.exe
build\vtildump.exe tests\vmprotect.vtil
```

## Modifications de NoVmp et VTIL

Voir [`third_party/FATHOM.md`](third_party/FATHOM.md) : NoVmp mis à jour pour le VTIL actuel, le portage x86, la gestion des versions de VMProtect.

## Tests

`emulator_test` vérifie l'émulateur natif de chaque version, et `vtildump` affiche [`tests/vmprotect.vtil`](tests/vmprotect.vtil), une routine traduite de VMProtect (l'exemple de VTIL, issu de [`tests/vmprotect.c`](tests/vmprotect.c)) ; la CI lance les deux, en x64 et en x86. Dans Fathom, [`extracmds/tests/test_tools.py`](https://github.com/EGKrb/Fathom/blob/main/extracmds/tests/test_tools.py) lance aussi `novmp` dans x64dbg et x32dbg sur un module lu en mémoire.

Aucun programme protégé par VMProtect ne fait partie des tests : VMProtect est commercial, et un binaire protégé embarque son runtime. Pour tester contre VMProtect lui-même, [`tests/protect_vmp_target.ps1`](tests/protect_vmp_target.ps1) compile [`tests/vmp_target.c`](tests/vmp_target.c) (des fonctions aux résultats connus, virtualisées avec le SDK de VMProtect) et le protège avec la démo officielle de VMProtect ; NoVmp se lance ensuite sur l'image décompressée.

## Licences

GPL-3.0 ([`LICENSE`](LICENSE)). NoVmp : GPL-3.0 ([`third_party/NoVmp/LICENSE`](third_party/NoVmp/LICENSE)). VTIL : BSD-3-Clause ([`third_party/VTIL-Core/LICENSE.md`](third_party/VTIL-Core/LICENSE.md)). Liés dans les exécutables : Capstone (BSD-3-Clause), Keystone (GPL-2.0, ou sa licence commerciale), linux-pe (MIT).
