## Coder ton circuit

Écris le code Scratch pour que ta LED s’allume lorsque le joueur ou la joueuse s’approche du hérisson.

--- task ---

Shut down your Raspberry Pi and disconnect its power before moving the wire. Move the jumper wire from **physical pin 1 (3V3)** to **GPIO21 (physical pin 40)**. Keep the LED and resistor connected in series. Reconnect the power when the wiring is ready.

Use the **GPIO number 21** in Scratch; physical pin 21 is a different pin.

![An LED and resistor connected in series between GPIO21 (physical pin 40) and GND (physical pin 6) on a Raspberry Pi.](images/Pi_21_Complete.png)

--- /task ---

--- task ---

Sur le Raspberry Pi, télécharge et ouvre le [projet de démarrage](https://rpf.io/p/en/scratch-led-game-get){:target="_blank"}.

--- collapse ---
---
title: Ouverture d'un projet Scratch 3 Desktop téléchargé
---

Une fois que tu as téléchargé le fichier zip à partir du lien ci-dessus, ouvre ton gestionnaire de fichiers et accède au dossier **Téléchargements**.

Trouve le fichier que tu viens de télécharger. Il se terminera par `.zip`.

Fais un clic droit sur le fichier et choisis « Extraire ici » pour l'extraire dans ton dossier Téléchargements.

Dans Scratch 3 Desktop, clique sur le menu `Fichier` et choisis `Importer depuis votre ordinateur`.

Navigue à nouveau vers ton dossier de téléchargements et sélectionne le fichier `scratch-physcomp1.sb3`.

Clique sur `OK` ou appuie sur `Enter`.

--- /collapse ---

--- /task ---

--- task ---

Assure-toi d'avoir sélectionné la **Scène**.

![Une section de l’interface Scratch avec un en-tête violet intitulé "Scène". En dessous, une petite vignette représentant un décor de forêt avec des arbres, de l’herbe et des formes vertes abstraites.](images/choose-stage.png)

--- /task ---

--- task ---

En utilisant l'extension `Simple Electronics`{:class="block3extensions"} du menu des blocs, ajoute les blocs suivants dans le bloc `si`{:class="block3control"}.

```blocks3
when green flag clicked
forever
if <[0] < (dist) > then
+turn LED (21 v) [on v] ::led extension
else
+turn LED (21 v) [off v] ::led extension
end
```

The starter calculates `dist`{:class="block3variables"} by subtracting the current distance from the previous distance. When the player moves closer to the hedgehog, `dist` is greater than 0, so the LED turns on — `else`{:class="block3control"} it turns off.

--- /task ---

--- task ---

Clique sur le drapeau vert. Utilise les touches fléchées et la LED pour chasser le hérisson !

--- /task ---

--- save ---
