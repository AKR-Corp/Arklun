<div align="center">

<img src="https://corp.akra13.fr/Softwares%20Images/ArklunIcon.png" width="120" alt="Arklun" />

# Arklun

**Tous les jeux de votre PC dans une seule fenêtre, sous Windows et sous Linux.**

![Version](https://img.shields.io/github/v/release/AKR-Corp/Arklun?label=version&include_prereleases&color=orange)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4)
![Linux](https://img.shields.io/badge/Linux-bêta-FCC624?logo=linux&logoColor=black)
![Licence](https://img.shields.io/badge/licence-propriétaire-red)
[![Site officiel](https://img.shields.io/badge/site-corp.akra13.fr-6e40c9)](https://corp.akra13.fr/produits/arklun/)

[**Télécharger**](#-téléchargement) · [Fonctionnalités](#-fonctionnalités) · [Windows et Linux](#-windows-et-linux-en-un-coup-dœil) · [Aide Linux](#-installer-sous-linux)

</div>

---

## 📸 Aperçu

<div align="center">
<img src="https://corp.akra13.fr/Softwares%20Images/ArklunScreen.png" width="820" alt="L'accueil d'Arklun : le jeu sélectionné en grand et le carrousel de jaquettes" />
<br><br>
<img src="https://corp.akra13.fr/Softwares%20Images/ArklunCloud.png" width="820" alt="L'onglet Cloud Xbox d'Arklun : les jeux Xbox Cloud Gaming jouables en streaming et le temps restant" />
</div>

## 📥 Téléchargement

<div align="center">
<table>
<tr>
<td width="50%" align="center" valign="top">
<h3>🖥️ Windows</h3>
<a href="https://dl.akra13.fr/Arklun">👉 <b>Télécharger le setup</b></a>
<br><br>
Windows 10 et 11
</td>
<td width="50%" align="center" valign="top">
<h3>🐧 Linux (bêta)</h3>
<a href="https://dl.akra13.fr/ArklunLinuxAppImage"><b>AppImage</b></a> ·
<a href="https://dl.akra13.fr/ArklunLinuxDeb"><b>deb</b></a> ·
<a href="https://dl.akra13.fr/ArklunLinuxRpm"><b>rpm</b></a>
<br><br>
x86_64, ou <a href="#-installer-sous-linux">en une commande</a>
</td>
</tr>
</table>
</div>

## ✨ À propos

**Arklun** rassemble tous les jeux installés sur votre PC : ceux de vos launchers et vos ROM sur **plus de 100 émulateurs**. Vous n'avez rien à configurer : il trouve vos jeux, ajoute les jaquettes et compte votre temps de jeu.

Il lance aussi en streaming les jeux **Xbox Cloud Gaming** de votre compte : cherchez dans tout le catalogue, cliquez, jouez, sans rien télécharger. Votre temps de jeu cloud restant s'affiche en direct, même pendant la partie.

Un jeu ou un émulateur installé plus tard apparaît tout seul. Arklun ne fournit aucun jeu ni aucune ROM.

## 🚀 Fonctionnalités

| | |
|---|---|
| 🎮 **Vos launchers** | Tous vos jeux réunis, lancés en un clic depuis la même bibliothèque. |
| ☁️ **Cloud Xbox** | Vos jeux Xbox Cloud Gaming en streaming, recherche dans tout le catalogue et temps restant en direct. |
| 🕹️ **Émulateurs** | Dolphin, Ryujinx, PCSX2, Cemu, RPCS3, RetroArch et bien d'autres, sur plus de 170 systèmes. |
| ⏱️ **Temps de jeu** | Par jeu, par compte, par jour et par heure, avec reprise de l'historique quand il existe. |
| 🏆 **Succès** | Steam, Xbox, Epic et GOG : progression détaillée et annonce animée à chaque déblocage. |
| 👤 **Comptes Steam** | Changement en quelques secondes, lancement d'un jeu sur le compte de votre choix. |
| 📷 **Captures et clips** | Steam, cloud Steam, Xbox et Minecraft dans la même galerie. |
| ⚡ **Menu rapide** | Un raccourci clavier pour lancer n'importe quel jeu ou logiciel. |
| 📺 **Mode TV** | Plein écran et navigation complète à la manette. |
| 📊 **Rétrospective** | Votre année en jeux, en 5 styles, exportée en haute définition. |
| 🔄 **Mises à jour** | Signées, sans toucher à vos réglages. |

## 🧭 Windows et Linux en un coup d'œil

| | 🖥️ Windows | 🐧 Linux (bêta) |
|---|---|---|
| **Steam** | ✅ | ✅ |
| **Epic Games, GOG, Amazon Games** | ✅ | ✅ avec Heroic |
| **Xbox / Microsoft Store, Ubisoft, EA, Battle.net, Riot, Rockstar** | ✅ | ❌ |
| **Xbox Cloud Gaming** | ✅ | ✅ avec Chrome, Edge ou Brave |
| **Lutris, Prism Launcher** | ❌ | ✅ |
| **Émulateurs** | ✅ | ✅ |
| **Protection des jeux cachés** | Windows Hello | Mot de passe du système |
| **Formats** | Setup | AppImage, deb, rpm |

## 🐧 Installer sous Linux

Cette commande choisit le format adapté à votre distribution et vérifie l'empreinte du fichier avant de l'installer :

```bash
curl -fsSL https://dl.akra13.fr/ArklunLinux | bash
```

| Distribution | Format installé | Démarrage vérifié sur |
|---|---|---|
| Ubuntu, Debian et dérivées | `deb` | Ubuntu 22.04 et 24.04, Debian 12 et 13 |
| Fedora | `rpm` | Fedora 44 et 45 |
| openSUSE | `rpm` | Tumbleweed |
| Arch et autres | `AppImage` | Arch |

<details>
<summary><b>Installation manuelle</b></summary>

```bash
# Ubuntu, Debian
sudo apt install ./Arklun.deb

# Fedora
sudo dnf install ./Arklun.rpm

# AppImage
chmod +x Arklun.AppImage && ./Arklun.AppImage
```

</details>

<details>
<summary><b>Désinstallation</b></summary>

```bash
sudo apt remove arklun      # deb
sudo dnf remove arklun      # rpm, Fedora
sudo zypper remove arklun   # rpm, openSUSE

# AppImage
rm ~/.local/bin/Arklun.AppImage ~/.local/share/applications/arklun.desktop ~/.local/share/icons/arklun.png
```

</details>

<details>
<summary><b>Bon à savoir sur la bêta</b></summary>

- **Pas encore testés :** SteamOS et son Mode Jeu, KDE Plasma, manette physique, accélération des cartes AMD, Intel et NVIDIA. La version ARM n'existe pas.
- **Wayland :** le raccourci du menu rapide est à autoriser une fois. Sinon, associez `Arklun --quick` à un raccourci de votre bureau.
- **GNOME d'origine :** sans zone de notification, « Fermer » réduit la fenêtre.
- **Un problème ?** [Signalez-le ici](https://github.com/AKR-Corp/Arklun/issues) en précisant votre distribution et votre bureau.

</details>

## 🔗 En savoir plus

<div align="center">

Page officielle : **[Arklun pour Windows](https://corp.akra13.fr/produits/arklun/)** · **[Arklun pour Linux](https://corp.akra13.fr/produits/arklun/)**

</div>

## ℹ️ À propos d'AKR Corp

Arklun fait partie de la suite de logiciels développés par **[AKR Corp](https://corp.akra13.fr)**.
Retrouvez tous nos outils sur **[corp.akra13.fr](https://corp.akra13.fr)**.

## 📄 Licence

Logiciel propriétaire — © 2026 AKR Corp. Ce dépôt sert de vitrine publique ; le code source n'est pas distribué ici. Toute redistribution du logiciel sans autorisation est interdite.
