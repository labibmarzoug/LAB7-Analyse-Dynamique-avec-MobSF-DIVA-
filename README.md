#  Laboratoire de Sécurité Android — Analyse Dynamique avec MobSF (DIVA)

---

## Étape 1 — Création d’un émulateur Android (AVD) sans Play Store (~10 min)

Pour réaliser une analyse dynamique avec MobSF, il est indispensable d’utiliser un émulateur **rooté**. Les images contenant le Play Store ne permettent pas cela. Il faut donc choisir une image système de type **Google APIs** ou **AOSP**.

###  Prérequis
- Android Studio installé
- SDK Android incluant une image **API 29 x86** (recommandée)

### Procédure

1. Ouvrir **Android Studio** → `Tools` → `Device Manager`
2. Cliquer sur **Create Device**
3. Sélectionner un modèle (ex : Pixel 4) → **Next**
4. Choisir une image système **sans Play Store** (ex : `x86 — API 29 — Google APIs`)
5. Finaliser avec **Finish**
<img width="893" height="680" alt="image" src="https://github.com/user-attachments/assets/579921bb-35b5-43d2-9845-c45456312cf8" />

###  Vérification

```bash
emulator -list-avds
```

**Résultat attendu :**
```
Pixel_4_API_29
```
<img width="448" height="38" alt="568221616-0e13c42a-3fd0-47d1-aa82-2df4ef31cc7b" src="https://github.com/user-attachments/assets/e486884c-e05a-4f09-877c-fbb2fbc826f5" />

---

##  Étape 2 — Clonage de MobSF et accès aux scripts AVD (~2 min)

MobSF met à disposition des scripts facilitant le lancement d’un émulateur configuré pour l’analyse dynamique.

```bash
git clone https://github.com/MobSF/Mobile-Security-Framework-MobSF.git
cd Mobile-Security-Framework-MobSF
```
<img width="1074" height="682" alt="image" src="https://github.com/user-attachments/assets/c47abc6f-9138-4245-8a64-d74d42334c87" />

---

##  Étape 3 — Démarrage de l’émulateur avec MobSF

```bash
bash scripts/android_emulator.sh Pixel_4_API_29
```

---

##  Étape 4 — Lancement de MobSF avec Docker

```bash
docker pull opensecurity/mobile-security-framework-mobsf:latest

docker run -it --rm \
  -p 8000:8000 \
  -p 1337:1337 \
  opensecurity/mobile-security-framework-mobsf:latest
```
<img width="1376" height="768" alt="lGihTijt" src="https://github.com/user-attachments/assets/521e5564-8456-4eb1-a2aa-2cdd5c20ac49" />

---

## Étape 5 — Installation de DIVA

```bash
wget https://github.com/payatu/diva-android/raw/master/DivaApplication.apk -O diva.apk
adb install diva.apk
```

---

##  Étape 6 — Analyse

### Statique
- Score de sécurité
- Permissions
- Secrets en dur
<img width="1281" height="616" alt="image" src="https://github.com/user-attachments/assets/2f5b5857-b601-4992-891c-3f9f9111b916" />
### Dynamique
- Logging
- Stockage
- WebView
- Cryptographie


<img width="1204" height="184" alt="image" src="https://github.com/user-attachments/assets/ac02ea2e-a2ee-40fb-b935-5697f4d3982b" />

---

## Conclusion

- Environnement configuré
- Analyse réalisée
- Vulnérabilités identifiées
