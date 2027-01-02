## Tester ton circuit

Dans cette étape, tu connecteras une LED à ton Raspberry Pi. Tu auras besoin de :

- Une LED
- 3 x fils de liaison prise-prise
- Une résistance (47 Ω est préférable)
- Un Raspberry Pi


--- task ---

Connecte un **fil de liaison** à la broche de ton Raspberry Pi indiquée sur le schéma. This is **physical pin 1 (3V3)** - it provides 3.3V power.

![Schéma de circuit d'un fil de liaison connecté à 3V3 sur un Raspberry Pi.](images/Pi_jumper_Test1.png)

--- /task ---

--- task ---

Insère la **longue patte** de ta LED dans l'autre extrémité de ce fil de liaison.

--- /task ---

--- task ---

Prends un deuxième fil de liaison prise - prise et fixe-le à la **patte courte** de ta LED.

Ça devrait ressembler à ceci :![Schéma de circuit d'un fil de liaison avec une LED câblée en série sur 3V3 sur un Raspberry Pi.](images/Pi_LED_test2.png)

--- /task ---

--- task ---

Prends une résistance et insère l'une de ses pattes dans l'extrémité libre du second fil de liaison.

L'ajout de la résistance à ton circuit réduit le **courant électrique** traversant le circuit ; cela empêchera la LED de griller.

--- /task ---

--- task ---

Insère l'autre patte d'une résistance dans un autre fil de liaison prise - prise :

![Schéma de circuit d'un fil de liaison avec une résistance et une LED câblée en série sur 3V3 sur un Raspberry Pi.](images/Pi_resistor_test3.png)

--- /task ---

--- task ---

Now, connect the loose jumper wire to **physical pin 6 (GND)** as shown in the diagram; this is a **ground** pin.

Dès que tu fermes le circuit en le connectant à ta broche de masse, ta LED devrait s'allumer !

![Schéma de circuit d'un circuit terminé avec un fil de liaison avec une résistance et une LED câblée en série à 3V3 sur un Raspberry Pi.](images/Pi_1_complete.png)

--- /task ---

--- collapse ---
---
title: À l'aide, ma LED ne fonctionne pas !
---
If your LED isn't lighting up, make sure you have the **long leg** connected to the 3V3 power pin (physical pin 1) and the **short leg** connected through the resistor to a ground pin (physical pin 6). Les LED ne fonctionnent que dans un sens !

Si ta LED **ne s'allume toujours pas**, vérifie que toutes tes connexions sont bien fixées et s'ajustent correctement, puis remplace ta LED par une autre si elle ne fonctionne toujours pas (celle-ci est peut-être cassée).

--- /collapse ---


--- collapse ---
---
title: Je souhaite en savoir plus sur les GPIO
---

GPIO signifie **G**eneral **P**urpose **I**nput/**O**utput. Les broches GPIO te permettent de créer des machines simples en envoyant un petit signal électrique à partir d'une broche, sur un fil, par une sortie ou une entrée, et retourne dans une broche de masse sur le Raspberry Pi pour créer un circuit. Tu peux programmer et contrôler les circuits que tu crées grâce à des programmes écrits avec Scratch !

Les câbles de liaison que nous utilisons pour le prototypage ont ce que l'on appelle des **connecteurs dupont** aux extrémités de ces câbles pour faciliter la création de circuits et de composants de connexion. Ces connecteurs sont fournis en deux types principaux : **Broche** et **Prise**. Les connecteurs **Broche** sont appelés ainsi parce qu'ils ont une petite broche en métal, alors que les connecteurs **Prise** ont un petit port qui accepte une broche pour faire une connexion.

--- /collapse ---
