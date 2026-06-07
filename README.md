# Rapport de Lab — OWASP UnCrackable Android Level 3

## Informations générales

| Champ | Valeur |
|---|---|
| Date | 07/06/2025 |
| Application | UnCrackable-Level3.apk |
| Package | sg.vantagepoint.uncrackable3 |
| Outils | JADX-GUI · apktool · Ghidra · ADB · apksigner |
| Périmètre | APK OWASP pédagogique — environnement émulateur isolé |

---

## Résumé des étapes réalisées

**Étape 1 — Analyse statique (JADX-GUI)**
- `verifyLibs()` calcule le CRC des `.so` et du DEX via la fonction native `baz()`.
- Si le CRC ne correspond pas → `tampered = 31337`.
- `onCreate()` appelle `showDialog()` si root ou tampered → l'app quitte.
- La vérification finale du mot de passe est déléguée à `check.check_code()` dans la couche native.

**Étape 2 — Décompilation avec apktool**
```
apktool d UnCrackable-Level3.apk -o uncrackable3
```
Résultat : dossier `uncrackable3/` avec `smali/`, `lib/arm64-v8a/libfoo.so`, `AndroidManifest.xml`.

**Étape 3 — Patch smali (suppression anti-root/tampered)**
- Fichier modifié : `smali/sg/vantagepoint/uncrackable3/MainActivity.smali`
- Remplacement du bloc `showDialog` par `return-void` dans `onCreate`.
- Méthode `showDialog` vidée : corps remplacé par `return-void`.

**Étape 4 — Patch natif avec Ghidra (anti-debug + anti-Frida)**
- Fonction `sub_73D0` dans `.init_array` : ouvre `/proc/self/maps`, détecte "frida"/"xposed", utilise `ptrace`.
- Patch : première instruction remplacée par `RET` → la fonction retourne immédiatement.
- `libfoo.so` patchée exportée et remplacée dans `lib/arm64-v8a/`.

**Étape 5 — Analyse native (Ghidra)**
- Fonction JNI : `Java_sg_vantagepoint_uncrackable3_Check_check_code` → appelle `FUN_001012c0`.
- `FUN_001012c0` : 90+ blocs LCG + malloc (obfuscation Tigress/O-LLVM) — logique parasite.
- Logique utile : 3 qwords écrits en fin de fonction = clé encodée (24 octets, little-endian).
- Vérification : comparaison octet par octet avec XOR entre `DAT_00107040/41/42` et `local_48`.

**Reconstruction et déploiement**
```
apktool b uncrackable3 -o UnCrackable-Level3-patched.apk
apksigner sign --ks "%USERPROFILE%\.android\debug.keystore" UnCrackable-Level3-patched.apk
adb uninstall owasp.mstg.uncrackable3
adb install -r UnCrackable-Level3-patched.apk
```

---

## Décodage de la clé secrète

```python
encoded = bytes.fromhex("1d0811130f1749150d0003195a1d1315080e5a0017081314")
xor_key = b"pizzapizzapizzapizzapizzapizza"
secret = bytes(a ^ b for a, b in zip(encoded, xor_key))
print(secret.decode())  # making owasp great again
```

**Clé secrète : `making owasp great again`**

---

## Techniques de protection identifiées

| Protection | Mécanisme | Contournement |
|---|---|---|
| Anti-root | `RootDetection.checkRoot1/2/3()` | Patch smali `return-void` |
| Anti-tamper | CRC check via `baz()` natif | Patch smali `return-void` |
| Anti-debug | `ptrace` dans `sub_73D0` | Patch Ghidra `RET` |
| Anti-Frida | Scan `/proc/self/maps` | Patch Ghidra `RET` |
| Obfuscation | LCG + malloc x90 (Tigress/O-LLVM) | Analyse fin de fonction |
| Clé encodée | XOR avec clé statique | Script Python |

---

## Recommandations défensives

1. Implémenter le pinning natif (BoringSSL) en complément des vérifications Java.
2. Utiliser une obfuscation dynamique (clé dérivée à l'exécution) plutôt qu'une clé XOR statique.
3. Combiner anti-debug natif avec détection d'émulateur pour rendre le patch Ghidra insuffisant seul.

---

## Clôture

- Analyse réalisée sur émulateur — aucune donnée réelle manipulée.
- APK pédagogique OWASP MSTG — cadre de formation autorisé.
