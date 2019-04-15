

Liste des commandes

* 01 Définir jour et heures ?
  * Example 01:00:13:39:13:13:01:07:e1:00:00:00:00 (peu avant 20h)
    * [0] => 01 cmd
    * [1] => 00
    * [2] => 13 => heure
    * [3] => 57 => minute
    * [4] => 13 => seconde ?
    * [5] => 13 => jours 
    * [6] => 01 => Mois
    * [7-8] 07:01 => Année
    * [9-12] 00
  * Reponse : 01:00:00

* 02 Changement de nom (envoyé sur deux echanges)
  * Example : 02:00:70:72:69:73:65:66:66:00:00:00:00:00:00:00:00:00:00:00:00:00 (défini le nom à "priseff")
  * Example : 02:00:61:7a:65:72:74:79:75:69:6f:70:71:73:64:66:67:68 >> 6a:6b:6c:6d
    * [2-21] Nom de la prise 
  * Reponse : 02:00:00

* 03 Changement d'etat 
  * Example : 0300010000 (ON)
  * Example : 0300000000 (OFF)

* 04 Lecture Status
  * Example : 04000000
  * Reponse : 04:00:01:00:00:00:34:ce:e9:00:84:00:00:00
    * [0] 04 => cmd
    * [1] 00
    * [2] 01 =>Etat
    * [4-7] 000034ce => Puissance mW
    * [8] ea ou e9 => Tension (V) (semble correspondre en vérifiant au voltmetre)?
    * [9-10] 

* 06 Écriture programmes horaires

* 07 Lecture programmes horaires
  * Example : 07:00:00:00

* 08 Écrit des valeurs relu par 09 (pas vu dans l'app)

* 09 ??  (pas vu dans l'app)
  * Reponse (test avec 09000000) : 09:00:00:00:09:ff:ff:07:e1:00

* 0a Lecture historique horaire

* 0b Lecture historique jours

* 0f Commande diverse 
Reset Values
  * Example 0f:00:00:00:00
  * Reponse 0f:00:00:00

Etat voyant ?
  * Example 0f:00:01:01:00
  * Example 0f:00:01:00:00
  * Reponse 0f:00:01:00

Inconnu
  * Example 0f:00:02:01:00

Inconnu
  * Example 0f:00:03:0a:01


* 10 Lecture info (voyant d'activité ?)
  * Example : 10:00:00:00
  * Réponse : 10:00:00:00:0a:00
  * Réponse : 10:00:01:00:0a:00

* 11 Numéro de série ?
  * Reponse (à 11:00:00:00) : 11:00:4d:4c:30:31:37:31:35:30:31:30:31:45:42:43:39:46:00:00
    * [2-17] ML017150101EBC9F  (les dernier chiffre corresponde à la MAC)

* FF ?
  * reponse (à FF:00:00:00) : ff:00:00:01:00:01





