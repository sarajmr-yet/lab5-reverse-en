#  Lab5 — Android Reverse Engineering : UnCrackable Level 2

> **Objectif** : Retrouver le flag caché dans une application Android en analysant son code natif avec **Ghidra** et **JADX**.

---

##  Outils utilisés

| Outil | Rôle |
|-------|------|
| [JADX](https://github.com/skylot/jadx) | Décompiler le code Java de l'APK |
| [Ghidra](https://ghidra-sre.org/) | Analyser la bibliothèque native `.so` |
| ADB | Interagir avec l'émulateur Android |

---

##  Flux d'analyse

```
Interface Android (Java)
        ↓  appel JNI via System.loadLibrary("foo")
   CodeCheck.a(String)
        ↓  délègue à la méthode native
   CodeCheck.bar(byte[])
        ↓  mappée dans libfoo.so
   Java_sg_vantagepoint_uncrackable2_CodeCheck_bar()
        ↓  appelle bar() interne
   strncmp(input, "Thanks for all the fish", 0x17)
        ↓
       FLAG
```

---

##  Étape 1 — Analyse Java avec JADX

Ouvrir l'APK dans JADX et naviguer vers :
`sg.vantagepoint.uncrackable2 → CodeCheck`

### Ce qu'on observe :

```java
public class CodeCheck {
    private native boolean bar(byte[] bArr);

    public boolean a(String str) {
        return bar(str.getBytes());
    }
}
```

**Conclusion** : La logique de vérification est dans la méthode **native** `bar()` → il faut analyser `libfoo.so`.

 *Demo :*

![JADX CodeCheck](screenshots/jadx_codecheck.png)

---

##  Étape 2 — Extraction de libfoo.so

```bash
# Extraire le fichier .so de l'APK
unzip UnCrackable-Level2.apk lib/x86_64/libfoo.so -d extracted/
```

---

##  Étape 3 — Analyse avec Ghidra

### 3.1 Ouvrir libfoo.so dans Ghidra

1. Lancer Ghidra → New Project → Import `libfoo.so`
2. Double-cliquer → lancer l'analyse automatique

### 3.2 Chercher strncmp dans la Symbol Table

`Window → Symbol Table` → filtrer par **`strncmp`**

On observe **1 seule référence** → c'est notre point d'entrée.

 *Demo :*

![Ghidra Symbol Table](screenshots/ghidra_symboltable.png)

### 3.3 Remonter jusqu'à la fonction JNI

- Clic droit sur `strncmp` → **Show References**
- La référence pointe vers `00010ffb` → label `Java_sg_vantagepoint_uncrackable2_CodeCheck_bar`
- Double-clic sur cette adresse dans le panneau References

 *Demo :*

![Ghidra References](screenshots/ghidra_references.png)

### 3.4 Lire le décompilateur

```c
// Décompilé par Ghidra
if (DAT_00014008 == '\x01') {
    builtin_strncpy(local_30, "Thanks for all the fish", 0x18);
    ...
    iVar1 = strncmp(__s1, local_30, 0x17);
    if (iVar1 == 0) {
        uVar2 = 1;  // 
    }
}
```

 *Demo :*

![Ghidra Decompiler](screenshots/ghidra_decompiler.png)

---

##  Étape 4 — Confirmation dans le Hex Viewer

Dans JADX, ouvrir `libfoo.so` en vue hexadécimale → à l'offset `0xF90` on voit clairement la chaîne en clair :

```
54 68 61 6E 6B 73 ...  →  "Thanks for all the fish"
```

 *Demo :*

![Hex View](screenshots/jadx_hexview.png)

---

##  Flag

```
Thanks for all the fish
```

