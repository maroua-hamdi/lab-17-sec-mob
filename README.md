# LAB 17 : Cracker OWASP Uncrackable Android Level 3

## Cours
Sécurité des applications mobiles

## Réalisé par
Hamdi Maroua

---

## 1. Présentation du Lab

Ce laboratoire porte sur l’analyse de l’application Android **OWASP Uncrackable Android Level 3**.

L’objectif principal est de comprendre les mécanismes de protection utilisés dans une application Android, notamment :

- L’anti-root
- L’anti-debug
- L’anti-tampering
- La vérification d’intégrité
- L’analyse du code Java
- L’analyse native
- La reconstruction d’une APK patchée
- La validation finale dans un émulateur Android

---



## 3. Outils utilisés

Pour réaliser ce lab, les outils suivants ont été utilisés :

- Android Studio
- Émulateur Android Pixel 5
- JADX-GUI
- Apktool
- Python
- PowerShell
- APK OWASP Uncrackable Android Level 3

---

## 4. Objectifs d’apprentissage

À la fin de ce lab, nous devons être capables de :

- Décompiler une APK Android
- Lire et analyser le code Java avec JADX-GUI
- Identifier les protections anti-root, anti-debug et anti-tampering
- Décompiler une APK avec Apktool
- Modifier les fichiers internes de l’application
- Reconstruire une APK patchée
- Comprendre une logique de vérification native
- Décoder une clé secrète avec une opération XOR
- Tester le résultat final dans un émulateur Android


---

## 5. Étape 1 : Analyse statique avec JADX-GUI

La première étape consiste à ouvrir l’application **UnCrackable-Level3.apk** avec **JADX-GUI**.

JADX-GUI permet de lire le code Java généré après décompilation de l’APK.

Dans le fichier `MainActivity`, on remarque la présence de plusieurs mécanismes de protection.

La méthode `verifyLibs()` vérifie l’intégrité des librairies natives de l’application.  
Elle compare les valeurs CRC des fichiers avec des valeurs attendues.

Si une modification est détectée, l’application considère qu’il y a une tentative de falsification.

<img width="1120" height="593" alt="pic2" src="https://github.com/user-attachments/assets/9c9ff24b-65a3-4a03-a398-f30431b3f7e4" />


---

## 6. Étape 2 : Analyse de la fonction verify()

Dans le fichier `MainActivity`, la fonction `verify()` est responsable de la vérification de la chaîne saisie par l’utilisateur.

Elle récupère le contenu du champ texte puis appelle la méthode :

    this.check.check_code(string)

Si la chaîne saisie est correcte, l’application affiche :

    Success!
    This is the correct secret.

Sinon, elle affiche un message d’échec.

Cette étape permet donc d’identifier l’endroit où se fait la vérification du secret.
<img width="1919" height="954" alt="pic4" src="https://github.com/user-attachments/assets/3493c9f8-1aa5-4dfc-87ad-e7120f3ad06a" />

---

## 7. Étape 3 : Décompilation de l’APK avec Apktool

Après l’analyse avec JADX-GUI, l’APK est décompilée avec **Apktool**.

La commande utilisée est :

    apktool d UnCrackable-Level3.apk -o uncrackable3

Cette commande crée un dossier nommé `uncrackable3`.

Ce dossier contient les fichiers internes de l’application, notamment :

- Les fichiers Smali
- Les ressources
- Le fichier AndroidManifest.xml
- Les librairies natives

<img width="2171" height="724" alt="pic5" src="https://github.com/user-attachments/assets/ebb040aa-0bb3-4494-ae42-3317cef4b57a" />


---

## 8. Étape 4 : Reconstruction de l’APK patchée

Après les modifications nécessaires dans les fichiers de l’application, l’APK est reconstruite avec Apktool.

La commande utilisée est :

    apktool b uncrackable3 -o UnCrackable-Level3-patched.apk

Cette commande permet de générer une nouvelle APK appelée :

    UnCrackable-Level3-patched.apk

<img width="2172" height="724" alt="pic6" src="https://github.com/user-attachments/assets/fc0ccdd5-2e98-4559-b57e-d318369239aa" />

---

## 9. Étape 5 : Confirmation de la génération de l’APK

Après la reconstruction, le terminal affiche un message confirmant que l’APK patchée a bien été générée.

Le message affiché est :

    Built apk into: UnCrackable-Level3-patched.apk

Cela confirme que l’étape de reconstruction a été réalisée avec succès.

<img width="1660" height="440" alt="pic9" src="https://github.com/user-attachments/assets/ea7a91a2-6717-41d0-9c9d-08680900383c" />

---

## 10. Étape 6 : Décodage de la clé secrète avec Python

Après l’analyse de la logique de vérification, une valeur encodée est récupérée.

Un script Python est utilisé pour appliquer une opération XOR entre la valeur encodée et une clé.

Le principe utilisé est le suivant :

    encoded = bytes.fromhex("valeur_hexadecimale")
    xor_key = b"cle_xor"
    secret = bytes(a ^ b for a, b in zip(encoded, xor_key))
    print("Clé secrète trouvée :", secret.decode())

Cette opération permet d’obtenir la chaîne secrète attendue par l’application.

<img width="1036" height="254" alt="pic11" src="https://github.com/user-attachments/assets/439a3886-5fa7-43ee-896d-1ef110a7a886" />

---

## 11. Étape 7 : Test final dans l’émulateur Android

L’application est ensuite testée dans un émulateur Android Pixel 5.

Après avoir saisi la bonne clé secrète, l’application affiche le message suivant :

    Success!
    This is the correct secret.

Ce message confirme que le secret saisi est correct et que l’analyse a été validée.

<img width="633" height="736" alt="pic13" src="https://github.com/user-attachments/assets/054dd658-40a5-4277-ad72-14ca2b380e49" />

---

## 12. Étape 8 : Détection Rooting ou Tampering

Avant la modification, l’application détecte un environnement rooté ou modifié.

Elle affiche alors le message suivant :

    Rooting or tampering detected
    This is unacceptable. The app is now going to exit.

Cette protection montre que l’application possède des mécanismes de sécurité contre :

- Le root
- Le debugging
- La modification de fichiers
- La falsification de l’application
<img width="340" height="770" alt="pic1" src="https://github.com/user-attachments/assets/a21c479a-6f5c-45e7-9e4e-6ba67d2db560" />

---

## 13. Résultat final

Le laboratoire a été réalisé avec succès.

Les étapes validées sont :

- Analyse du code avec JADX-GUI
- Identification de la méthode `verifyLibs()`
- Identification de la fonction `verify()`
- Décompilation de l’APK avec Apktool
- Reconstruction de l’APK patchée
- Décodage de la clé secrète avec Python
- Test final dans l’émulateur Android
- Affichage du message de succès

---

## 14. Conclusion

Ce lab a permis de comprendre comment une application Android peut intégrer plusieurs protections de sécurité.

Grâce à l’analyse statique avec JADX-GUI, à la décompilation avec Apktool, à l’analyse de la logique de vérification et au test dans un émulateur Android, nous avons pu comprendre le fonctionnement interne de l’application **OWASP Uncrackable Android Level 3**.

Ce travail est réalisé uniquement dans un cadre pédagogique, académique et légal.

---
