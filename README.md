# DM-LAB-8---Threads-AsyncTask-et-Handler

Aperçu
Ce travail pratique apprend à exécuter un traitement long (ex. calcul lourd, chargement d’image) sans bloquer l’interface. Le lab construit une application Android avec des boutons : un bouton lance un traitement long, un autre affiche un Toast immédiatement. Si l’UI reste fluide, la programmation asynchrone est correcte.

---

Objectifs
Comprendre UI Thread et Worker Thread
Créer un Thread avec Runnable
Mettre à jour l’interface avec View.post(...) et Handler
Utiliser une AsyncTask (approche pédagogique) avec progression
Éviter les erreurs classiques (UI bloquée, mise à jour UI hors thread principal)

---

Concepts
1) UI Thread (Main Thread)
C’est le thread qui :
affiche l’écran (boutons, textes, images)
gère les clics
exécute onCreate()
Règle : si un traitement long tourne dans le UI Thread, l’application se fige → Android peut afficher ANR (Application Not Responding).
2) Worker Thread (Thread de fond)
C’est un thread utilisé pour :
calculs lourds
accès réseau
chargement long
Il travaille “en arrière-plan” pendant que l’UI reste réactive.
3) Problème principal
Un Worker Thread n’a pas le droit de modifier directement une View (TextView, ImageView, ProgressBar).
Sinon : erreur CalledFromWrongThreadException.
4) Solutions pour revenir au UI Thread
view.post(runnable) : exécute un code sur le UI thread via la View
Handler(Looper.getMainLooper()).post(runnable) : poste un code sur le UI thread
runOnUiThread(runnable) : exécute un code sur le UI thread
5) AsyncTask (pédagogique)
AsyncTask exécute doInBackground() dans un thread de fond, puis revient automatiquement sur l’UI thread dans :
onPreExecute() (avant)
onProgressUpdate() (pendant)
onPostExecute() (après)

---

Étape 0 — Ce que l’application doit faire
L’application contient :
un TextView pour afficher le statut
une ProgressBar horizontale
un ImageView
3 boutons :
Charger image (Thread)
Calcul lourd (AsyncTask)
Afficher Toast (doit marcher même pendant le traitement)

---

Étape 1 — Créer le projet
Ouvrir Android Studio → New Project
Choisir Empty Views Activity
Nom : LabThreadsAsyncTask
Langage : Java
Finish


--
