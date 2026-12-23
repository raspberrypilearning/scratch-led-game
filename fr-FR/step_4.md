## Ajouter une autre LED

Ajoute une autre LED pour indiquer que tu te déplaces dans la mauvaise direction.

--- task ---

Connecte une autre ampoule LED à ton Raspberry Pi en utilisant une broche numérotée différente et une autre broche de masse.

Dans cet exemple, la broche 20 a été utilisée :

![Une carte Raspberry Pi 5 reliée à deux LED, une rouge et une verte, à l’aide de résistances et de fils de liaison. La LED rouge est reliée à une broche GPIO via une résistance, avec des fils noir et rouge. La LED verte est connectée de la même manière, avec des fils violet et noir. Le schéma montre les broches GPIO utilisées, avec les LED raccordées selon un montage électrique simple à des fins de démonstration. La carte comporte des ports HDMI, USB et Ethernet bien visibles, ainsi que les inscriptions "Raspberry Pi 5" et "HDMI".](images/extra_LED.png)

--- /task ---

**Astuce :** assure-toi de te rappeler à quelle broche GPIO numérotée tu connectes la longue patte de ta LED, tu devras l'utiliser dans ton code !

--- task ---

Fais un clic droit sur le script de la scène qui calcule la distance jusqu'au hérisson, et duplique-le pour qu'il y en ait deux dans ton espace de travail.

![L'image montre une interface de blocs de codage, spécifiquement pour la programmation Scratch. Le bloc visible est une boucle "répéter indéfiniment" qui exécute un bloc conditionnel "si… alors… sinon". Il comprend la diffusion de messages "LEDOn" et "LEDOff" en fonction d'une condition. Un menu déroulant s'affiche, offrant les options "Dupliquer," "Ajouter un commentaire," et "Supprimer le bloc," probablement pour modifier le bloc sélectionné. Le contexte semble être celui d'un utilisateur interagissant avec l'environnement de programmation par blocs de Scratch, et se concentrant sur le contrôle du comportement d'une LED.](images/duplicate-script.png)

--- /task ---

--- task ---

Dans le nouveau script, change le numéro dans les blocs `turn LED (21) [on]`{:class="block3extensions"} et `turn LED (21) [off v]`{:class="block3extensions" } avec le nouveau numéro de ta deuxième LED.

Dans cet exemple, la broche 20 a été utilisée :

```blocks3
when green flag clicked
forever
if <[0] < (dist) > then
+turn LED (20 v) [on v] ::led extension
else
+turn LED (20 v) [off v] ::led extension
end
```

--- /task ---

--- task ---

Inverse les deux paramètres `on`{:class="block3extensions"} et `off`{:class="block3extensions"} dans ton second script pour qu’il ressemble à ceci :

```blocks3
when green flag clicked
forever
if <[0] < (dist) > then
+turn LED (20 v) [off v] ::led extension
else
+turn LED (20 v) [on v] ::led extension
end
```

Et ta nouvelle LED s'allumera lorsque tu seras plus loin de ton objectif.

--- /task ---


--- save ---
