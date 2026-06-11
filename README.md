# LAB-17-Cracker-OWASP-Uncrackable-Android-Level-3
Patch smali – Supprimer le message « tampered » / root
1. Ouvrir le bon fichier (attention : le chemin est important !)
Le package dans cette APK Level 3 est sg.vantagepoint (et non com.owasp – c’est normal pour ce challenge).
Dans ton dossier uncrackable3/ (celui créé par apktool), ouvre ce fichier précis :
Chemin exact :
uncrackable3/smali/sg/vantagepoint/uncrackable3/MainActivity.smali
Comment l’ouvrir :
Avec VS Code (recommandé) :
Ouvre VS Code
Fichier → Ouvrir un dossier → sélectionne le dossier uncrackable3
Dans l’explorateur de gauche, va dans : smali → sg → vantagepoint → uncrackable3 → double-clic sur MainActivity.smali
Ou avec Notepad++ : Fichier → Ouvrir → même chemin.
Tu vois en tout premier ligne :
.class public Lsg/vantagepoint/uncrackable3/MainActivity;
Parfait, c’est le bon fichier.
Uploaded Image
2. Chercher le bloc d’erreur (Ctrl + F)
Appuie sur Ctrl + F (Rechercher)
Tape exactement : showDialog
Appuie sur Entrée
Tu vas trouver 3 résultats (clique sur Suivant pour passer de l’un à l’autre) :
Résultat 1 → la méthode complète showDialog (qui crée le popup « This is unacceptable... »)
Résultat 2 → L’appel dans onCreate ← C’EST CELUI QUE NOUS ALLONS PATCHER
Résultat 3 → la méthode synthétique access$000
3. Le bloc exact à modifier (copie-colle)
Descends jusqu’au 2ème résultat (dans la méthode onCreate).
Tu vas voir exactement ce bloc (vers la ligne ~126) :
smali
.line 126
invoke-static {}, Lsg/vantagepoint/util/RootDetection;->checkRoot1()Z
move-result v0
if-nez v0, :cond_0
invoke-static {}, Lsg/vantagepoint/util/RootDetection;->checkRoot2()Z
move-result v0
if-nez v0, :cond_0
invoke-static {}, Lsg/vantagepoint/util/RootDetection;->checkRoot3()Z
move-result v0
if-nez v0, :cond_0
invoke-virtual {p0}, Lsg/vantagepoint/uncrackable3/MainActivity;->getApplicationContext()Landroid/content/Context;
move-result-object v0
invoke-static {v0}, Lsg/vantagepoint/util/IntegrityCheck;->isDebuggable(Landroid/content/Context;)Z
move-result v0
if-nez v0, :cond_0
sget v0, Lsg/vantagepoint/uncrackable3/MainActivity;->tampered:I
if-eqz v0, :cond_1

:cond_0
const-string v0, "Rooting or tampering detected."
invoke-direct {p0, v0}, Lsg/vantagepoint/uncrackable3/MainActivity;->showDialog(Ljava/lang/String;)V
.line 130

:cond_1
new-instance v0, Lsg/vantagepoint/uncrackable3/CodeCheck;
4. Deux méthodes de patch (choisis la plus simple)
Méthode A – La plus simple et recommandée pour débutants
Sélectionne uniquement ces 2 lignes :
smali
const-string v0, "Rooting or tampering detected."
invoke-direct {p0, v0}, Lsg/vantagepoint/uncrackable3/MainActivity;->showDialog(Ljava/lang/String;)V
Remplace-les par :
smali
return-void
Le bloc devient maintenant :
smali
:cond_0
return-void
.line 130

:cond_1
new-instance v0, Lsg/vantagepoint/uncrackable3/CodeCheck;
Méthode B – Alternative (un peu plus propre)
Remplace tout le bloc d’erreur par :
smali
:cond_0
goto :cond_1   # on saute directement le message d’erreur
5. Bonus : Neutraliser complètement la méthode showDialog (optionnel mais très propre)
Descends au 1er résultat de la recherche (la méthode showDialog).
Remplace tout le contenu de la méthode par ceci (garde les .method et .end method) :
smali
.method private showDialog(Ljava/lang/String;)V
.locals 3
return-void
.end method
6. Sauvegarder
Appuie sur Ctrl + S (ou Fichier → Enregistrer)
7. Recompiler l’APK
Ouvre un terminal (ou PowerShell sur Windows) dans le dossier où se trouve uncrackable3 et tape :
Bash
apktool b uncrackable3 -o UnCrackable-Level3-patched.apk
8. Signer l’APK (obligatoire)
Sur Linux / WSL / Mac :
Bash
apksigner sign --ks ~/.android/debug.keystore UnCrackable-Level3-patched.apk
Sur Windows :
cmd
apksigner sign --ks "C:\Users\TON_NOM\.android\debug.keystore" UnCrackable-Level3-patched.apk
(Le mot de passe du keystore est par défaut : android)
9. Installer et tester
Bash
adb install -r UnCrackable-Level3-patched.apk
Ouvre l’application sur l’émulateur.
Uploaded ImageCe que tu dois voir :
L’app s’ouvre directement sur l’écran « Enter the secret code »
Aucun popup « Rooting or tampering detected. » n’apparaît
Tu peux maintenant taper du texte sans que l’app ne quitte
Bravo ! Cette partie Java/smali est terminée.
