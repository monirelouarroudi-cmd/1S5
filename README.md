# Vacances — Séance 1 : Récurrence, suites et limites de suites

**Date :** mercredi 23 décembre, 19h
**Programme :** TG‑02, TG‑03, DM 1 (récurrence et suites) + TG‑26 à 31, DM 7 et 8 (limites de suites)
**Objectif du trimestre :** passer de 7,5 à 12 de moyenne, bac blanc fin janvier

> Cette séance suit les intitulés de ton planning. Je n'ai pas les feuilles TG‑02, 03 et 26 à 29 sous les yeux : si une notion de ces feuilles manque, dis‑le‑moi et je l'ajoute.

---

## 🗺️ Le plan des 5 séances (où on en est)

```mermaid
flowchart LR
    S1["SÉANCE 1<br/>Mer 23 déc · 19h<br/>Récurrence, suites, limites<br/>⬅ AUJOURD'HUI"]:::today --> S2["SÉANCE 2<br/>Ven 25 déc · 14h<br/>Géométrie : vecteurs,<br/>droites, plans, sections"]
    S2 --> S3["SÉANCE 3<br/>Mar 29 déc · 19h<br/>Produit scalaire,<br/>projeté, sphère"]
    S3 --> S4["SÉANCE 4<br/>Mer 30 déc · 19h<br/>Dénombrement<br/>+ loi binomiale"]
    S4 --> S5["SÉANCE 5<br/>Sam 2 janv · 19h<br/>Continuité, TVI,<br/>dérivées, convexité"]
    S5 --> BB["BAC BLANC<br/>fin janvier"]:::goal
    classDef today fill:#1f6feb,color:#ffffff,stroke:#0b3d91,stroke-width:3px
    classDef goal fill:#2da44e,color:#ffffff,stroke:#116329,stroke-width:3px
```

## 🎯 Ce qu'on fait aujourd'hui

```mermaid
flowchart TD
    T["SÉANCE 1 — 2 heures"] --> A["1. Fiche règles<br/>20 min"]
    A --> B["2. Schémas astuces<br/>10 min"]
    B --> C["3. Exercices faciles<br/>20 min"]
    C --> D["4. Exercices moyens<br/>30 min"]
    D --> E["5. Exercices difficiles<br/>25 min"]
    E --> F["6. Très difficile type bac<br/>15 min"]
    F --> G["7. Bilan + devoir"]
```

## 🧭 La carte du chapitre

```mermaid
flowchart TD
    M["RÉCURRENCE, SUITES, LIMITES"] --> R["RÉCURRENCE<br/>Initialisation, hérédité, conclusion"]
    M --> S["SUITES<br/>Variations, bornes,<br/>a·u + b, u(n+1) = f(u(n))"]
    M --> L["LIMITES<br/>Formes indéterminées,<br/>gendarmes, comparaison,<br/>convergence monotone"]
    M --> P["PYTHON<br/>Seuil avec while"]
    R --> X["Formules, inégalités,<br/>divisibilité"]
    S --> Y["Encadrer, monotonie,<br/>limite"]
    L --> Z["4 méthodes<br/>+ 2 théorèmes"]
```

---

# 1. Fiche règles

## 1.1 Raisonnement par récurrence

> **Initialisation :** vérifier $`\mathcal P(n_0)`$.
> **Hérédité :** on suppose $`\mathcal P(n)`$ vraie pour un $`n\ge n_0`$ **fixé**, on démontre $`\mathcal P(n+1)`$.
> **Conclusion :** « par récurrence, $`\mathcal P(n)`$ est vraie pour tout $`n\ge n_0`$ ».

## 1.2 Variations d'une suite

- $`u_{n+1}-u_n\ge0`$ pour tout $`n`$ : **croissante** ; $`\le0`$ : **décroissante**.
- Si $`u_n>0`$ : comparer $`\dfrac{u_{n+1}}{u_n}`$ à $`1`$.
- Par récurrence : montrer $`u_{n+1}\ge u_n`$ en partant de $`u_n\ge u_{n-1}`$ et en appliquant $`f`$ croissante.

## 1.3 Limites : règles

Limites de référence :

$$\lim n=+\infty\qquad\lim\sqrt n=+\infty\qquad\lim\frac1n=0$$

Limite de $`q^n`$ :

| Valeur de $`q`$ | Limite de $`q^n`$ |
|---|---|
| $`q>1`$ | $`+\infty`$ |
| $`-1<q<1`$ | $`0`$ |
| $`q\le-1`$ | pas de limite |

Formes indéterminées (à ne jamais « calculer ») :

$$+\infty-\infty\qquad\frac\infty\infty\qquad0\times\infty\qquad\frac00$$

## 1.4 Théorèmes sur les limites

- **Comparaison :** $`u_n\ge v_n`$ à partir d'un rang et $`v_n\to+\infty`$ $`\Rightarrow`$ $`u_n\to+\infty`$ (de même avec $`\le`$ et $`-\infty`$).
- **Gendarmes :** $`v_n\le u_n\le w_n`$ et $`v_n,w_n\to\ell`$ $`\Rightarrow`$ $`u_n\to\ell`$.
- **Convergence monotone :** toute suite **croissante majorée** converge ; toute suite **décroissante minorée** converge. (Toute suite croissante non majorée tend vers $`+\infty`$.)
- **Passage à la limite :** si $`u_{n+1}=f(u_n)`$, $`f`$ continue et $`u_n\to\ell`$, alors $`\ell=f(\ell)`$.

## 1.5 Suites $`u_{n+1}=au_n+b`$

$$\ell=\frac b{1-a}\qquad v_n=u_n-\ell\text{ est géométrique de raison }a\qquad u_n=\ell+(u_0-\ell)a^n$$

Converge vers $`\ell`$ si $`-1<a<1`$.

## 1.6 Python

```python
def seuil():
    u = 100
    n = 0
    while u <= 200:        # condition CONTRAIRE de u > 200
        u = 1.1 * u
        n = n + 1
    return n               # return HORS de la boucle
```

---

# 2. 💡 Astuces en schémas : les exercices qui reviennent

## Astuce 1 — Rédiger une récurrence (formule, inégalité, divisibilité)

```mermaid
flowchart TD
    Q["Montrer par récurrence que P(n) est vraie pour tout n"] --> I["1. INITIALISATION<br/>Vérifier P au premier rang (souvent n = 0)"]
    I --> H["2. HÉRÉDITÉ<br/>Supposer P(n) vraie, n fixé (hypothèse de récurrence)<br/>Écrire ce qu'on VEUT au rang n+1"]
    H --> T{"Quel type de P(n) ?"}
    T -->|"Formule : u(n) = ..."| T1["Partir de u(n+1) = f(u(n))<br/>Remplacer u(n) par la formule<br/>Retomber sur la formule au rang n+1"]
    T -->|"Inégalité"| T2["Partir de l'hypothèse<br/>Multiplier ou additionner<br/>Finir par une évidence : car n ≥ 0"]
    T -->|"Divisibilité"| T3["Écrire a^(n+1) − b = a(a^n − b) + multiple<br/>Exemple : 4^(n+1) − 1 = 4(4^n − 1) + 3"]
    T1 --> C["3. CONCLUSION<br/>Par récurrence, P(n) est vraie pour tout n"]
    T2 --> C
    T3 --> C
```

## Astuce 2 — Quelle méthode pour quelle limite ?

```mermaid
flowchart TD
    L["Calculer la limite de u(n)"] --> R{"Une forme indéterminée ?<br/>∞ − ∞ , ∞ / ∞ , 0 × ∞ , 0 / 0"}
    R -->|"Non"| OK["Appliquer directement les règles<br/>somme, produit, quotient"]
    R -->|"Oui"| T{"Quel type d'expression ?"}
    T -->|"Polynôme ou fraction en n"| M1["Factoriser le terme dominant<br/>ou comparer les degrés"]
    T -->|"Différence de racines"| M2["Quantité conjuguée<br/>(a − b)(a + b) = a² − b²"]
    T -->|"Quotient avec a^n et b^n"| M3["Diviser par la plus grande base<br/>puis q^n tend vers 0"]
    T -->|"Terme oscillant : sin n, (−1)^n"| M4["GENDARMES<br/>Encadrer par deux suites<br/>de même limite"]
    T -->|"Plus grand qu'une suite qui diverge"| M5["COMPARAISON<br/>u(n) ≥ v(n) et v(n) → +∞"]
```

## Astuce 3 — Suite u(n+1) = f(u(n)) : toujours dans cet ordre

```mermaid
flowchart TD
    A["1. ENCADRER<br/>Récurrence : a ≤ u(n) ≤ b"] --> B["2. MONOTONIE<br/>Signe de u(n+1) − u(n)<br/>(factoriser !)"]
    B --> K{"u(n+1) = racine de g(u(n)) ?"}
    K -->|"Oui"| K1["Calculer u(n+1)² − u(n)² = g(u(n)) − u(n)²<br/>Factoriser (a − u(n))(u(n) + b)<br/>Signe immédiat car u ≥ 0"]
    K -->|"Non"| K2["Calculer u(n+1) − u(n) directement<br/>ou récurrence avec f croissante"]
    K1 --> C["3. CONVERGENCE<br/>Croissante + majorée → converge<br/>Décroissante + minorée → converge"]
    K2 --> C
    C --> D["4. LIMITE<br/>Résoudre ℓ = f(ℓ)<br/>REJETER la solution hors de l'encadrement"]
```

## Astuce 4 — Suite u(n+1) = a·u(n) + b (arithmético‑géométrique)

```mermaid
flowchart LR
    A["1. POINT FIXE<br/>ℓ = a·ℓ + b<br/>donc ℓ = b / (1 − a)"] --> B["2. SUITE AUXILIAIRE<br/>v(n) = u(n) − ℓ<br/>Montrer v(n+1) = a·v(n)"]
    B --> C["3. FORMULE<br/>v(n) = v(0)·a^n<br/>u(n) = ℓ + (u(0) − ℓ)·a^n"]
    C --> D{"Valeur de a ?"}
    D -->|"−1 < a < 1"| E["u(n) → ℓ"]
    D -->|"a > 1"| F["Diverge<br/>(± ∞ selon le signe de u(0) − ℓ)"]
```

## Astuce 5 — Python : le seuil avec while

```mermaid
flowchart TD
    S["DÉPART<br/>u = u0 et n = 0"] --> C{"Condition CONTRAIRE vraie ?<br/>Exemple : on veut u > 200<br/>donc while u ≤ 200"}
    C -->|"Oui : on continue"| B["u = f(u)<br/>n = n + 1"]
    B --> C
    C -->|"Non : seuil dépassé"| R["return n<br/>aligné avec while<br/>HORS de la boucle"]
```

**Pièges à éviter :**

| On veut… | Écrire dans le `while` |
|---|---|
| `u > 200` | `while u <= 200:` |
| `u >= 200` | `while u < 200:` |
| `u < 10` | `while u >= 10:` |
| `abs(u - 3) < 1e-3` | `while abs(u - 3) >= 1e-3:` |

En cas de doute : **tester à la main** les 2 ou 3 premiers tours.

---

# 3. Exercices

## 🟢 Niveau facile

**F1.** Déterminer les limites :

- a) $`\dfrac{4n-1}{2n+3}`$
- b) $`-n^2+5n`$
- c) $`3+\left(\dfrac23\right)^n`$
- d) $`\dfrac{\sqrt n}{n}`$
- e) $`\dfrac{(-1)^n}{n}`$ (gendarmes)

**F2.** $`u_0=2`$ et $`u_{n+1}=u_n+2n+1`$. Montrer par récurrence que $`u_n=n^2+2`$.

**F3.** Montrer par récurrence que $`3^n\ge2n+1`$ pour tout $`n\in\mathbb N`$.

**F4.** Une quantité vaut $`100`$ et augmente de $`10\,\%`$ à chaque étape. Écrire une fonction Python qui renvoie la première étape où elle dépasse $`200`$. Donner le résultat.

<details>
<summary><b>Corrections faciles</b></summary>

**F1.**

- a) $`\dfrac{4n-1}{2n+3}=\dfrac{4-\frac1n}{2+\frac3n}\to2`$.
- b) $`-n^2+5n=-n^2\left(1-\frac5n\right)\to-\infty`$.
- c) $`\left(\frac23\right)^n\to0`$ donc la limite est $`3`$.
- d) $`\dfrac{\sqrt n}{n}=\dfrac1{\sqrt n}\to0`$.
- e) $`-\dfrac1n\le\dfrac{(-1)^n}{n}\le\dfrac1n`$ et les deux bornes tendent vers $`0`$ : par gendarmes, la limite est $`0`$.

**F2.**

*Initialisation :* $`u_0=2=0^2+2`$ ✔.

*Hérédité :* on suppose $`u_n=n^2+2`$. Alors

$$u_{n+1}=u_n+2n+1=n^2+2+2n+1=(n+1)^2+2$$

*Conclusion :* $`u_n=n^2+2`$ pour tout $`n`$.

**F3.**

*Initialisation :* $`3^0=1\ge1`$ ✔.

*Hérédité :* on suppose $`3^n\ge2n+1`$. Alors $`3^{n+1}=3\times3^n\ge6n+3\ge2n+3=2(n+1)+1`$ car $`4n\ge0`$.

*Conclusion :* l'inégalité est vraie pour tout $`n`$.

**F4.**

```python
def etape():
    v = 100
    n = 0
    while v <= 200:
        v = 1.1 * v
        n = n + 1
    return n
```

$`1{,}1^n>2\iff n>\dfrac{\ln2}{\ln1{,}1}\approx7{,}27`$. La fonction renvoie **8** ($`100\times1{,}1^7\approx194{,}9`$ et $`100\times1{,}1^8\approx214{,}4`$).
</details>

---

## 🟡 Niveau moyen

**M1.** Déterminer :

- a) $`\sqrt{n^2+n+1}-n`$
- b) $`\dfrac{n^2+(-1)^n}{n^2+1}`$
- c) $`n-\sqrt n`$
- d) $`\dfrac{3^n+2^n}{3^n-2^n}`$

**M2.** Montrer par récurrence que $`4^n-1`$ est divisible par $`3`$ pour tout $`n`$.

**M3.** $`u_0=0`$ et $`u_{n+1}=\sqrt{2u_n+3}`$.

1. Montrer que $`0\le u_n\le3`$ pour tout $`n`$.
2. Montrer que $`(u_n)`$ est croissante.
3. En déduire que $`(u_n)`$ converge et déterminer sa limite.
4. Écrire une fonction Python qui renvoie le premier rang tel que $`3-u_n<10^{-3}`$.

**M4.** $`u_0=1`$ et $`u_{n+1}=3u_n-4`$. Calculer $`\ell`$ (solution de $`\ell=3\ell-4`$), poser $`v_n=u_n-\ell`$, exprimer $`u_n`$ puis sa limite.

**M5.** On pose $`u_n=\left(\dfrac12\right)^n`$ et $`S_n=u_0+u_1+\dots+u_n`$. Calculer $`S_n`$ puis écrire un script qui renvoie le premier $`n`$ tel que $`S_n>1{,}99`$.

<details>
<summary><b>Corrections moyennes</b></summary>

**M1.**

a)

$$\sqrt{n^2+n+1}-n=\frac{n+1}{\sqrt{n^2+n+1}+n}=\frac{1+\frac1n}{\sqrt{1+\frac1n+\frac1{n^2}}+1}\longrightarrow\frac12$$

b) Comme $`-1\le(-1)^n\le1`$ :

$$\frac{n^2-1}{n^2+1}\le\frac{n^2+(-1)^n}{n^2+1}\le\frac{n^2+1}{n^2+1}=1$$

Le minorant tend vers $`1`$ ; par gendarmes la limite est $`1`$.

c) $`n-\sqrt n=n\left(1-\frac1{\sqrt n}\right)\to+\infty`$.

d) On divise par $`3^n`$ : $`\dfrac{1+\left(\frac23\right)^n}{1-\left(\frac23\right)^n}\to1`$.

**M2.**

*Initialisation :* $`4^0-1=0`$, divisible par $`3`$ ✔.

*Hérédité :* on suppose $`4^n-1=3k`$ ($`k`$ entier). Alors

$$4^{n+1}-1=4\cdot4^n-1=4(3k+1)-1=12k+3=3(4k+1)$$

qui est divisible par $`3`$.

*Conclusion :* vrai pour tout $`n`$.

**M3.**

1. *Initialisation :* $`u_0=0\in[0;3]`$ ✔. *Hérédité :* si $`0\le u_n\le3`$, alors $`3\le2u_n+3\le9`$ et, la racine étant croissante, $`\sqrt3\le u_{n+1}\le3`$, donc $`0\le u_{n+1}\le3`$.

2. $`u_{n+1}^2-u_n^2=2u_n+3-u_n^2=(3-u_n)(u_n+1)\ge0`$ d'après 1. Comme $`u_n,u_{n+1}\ge0`$, on a $`u_{n+1}\ge u_n`$ : croissante.

3. Croissante et majorée par $`3`$ : elle converge vers $`\ell\in[0;3]`$. Par continuité de la racine, $`\ell=\sqrt{2\ell+3}`$, soit $`\ell^2-2\ell-3=0\iff(\ell-3)(\ell+1)=0`$. Comme $`\ell\ge0`$ : **$`\ell=3`$**.

4.
```python
from math import sqrt

def rang():
    u = 0
    n = 0
    while 3 - u >= 1e-3:
        u = sqrt(2 * u + 3)
        n = n + 1
    return n
```
La fonction renvoie **8** ($`u_8\approx2{,}99935`$).

**M4.** $`\ell=3\ell-4\iff2\ell=4\iff\ell=2`$. $`v_n=u_n-2`$ : $`v_{n+1}=3u_n-4-2=3(u_n-2)=3v_n`$, avec $`v_0=-1`$ :

$$v_n=-3^n\qquad u_n=2-3^n\longrightarrow-\infty$$

(Ici $`a=3>1`$ : pas de convergence.)

**M5.**

$$S_n=\frac{1-\left(\frac12\right)^{n+1}}{1-\frac12}=2-\left(\frac12\right)^n$$

$`S_n>1{,}99\iff\left(\frac12\right)^n<0{,}01\iff n>6{,}64`$.

```python
def seuil():
    n = 0
    S = 1
    while S <= 1.99:
        n = n + 1
        S = S + 0.5 ** n
    return n
```

La fonction renvoie **7** ($`S_6=1{,}984375`$ et $`S_7\approx1{,}9922`$).
</details>

---

## 🟠 Niveau difficile

**D1 (méthode de Héron).** $`u_0=2`$ et $`u_{n+1}=\dfrac12\left(u_n+\dfrac2{u_n}\right)`$.

1. Calculer $`u_1`$ et $`u_2`$.
2. Montrer que $`u_{n+1}-\sqrt2=\dfrac{(u_n-\sqrt2)^2}{2u_n}`$ et en déduire que $`u_n\ge\sqrt2`$ pour tout $`n`$ (récurrence).
3. Montrer que $`(u_n)`$ est décroissante.
4. Conclure à la convergence et déterminer la limite.

**D2 (suite auxiliaire).** $`u_0=3`$ et $`u_{n+1}=2u_n-n`$.

1. Calculer $`u_1`$, $`u_2`$, $`u_3`$.
2. Montrer par récurrence que $`u_n=2^{n+1}+n+1`$.
3. En déduire $`\lim u_n`$.
4. Retrouver ce résultat en posant $`v_n=u_n-n-1`$ (montrer que $`(v_n)`$ est géométrique).
5. Écrire un script qui renvoie le premier rang tel que $`u_n>1000`$.

**D3 (limites et comparaison).** On pose $`u_n=\dfrac{n+\cos n}{n-\sin n}`$ pour $`n\ge2`$.

1. Encadrer $`u_n`$ puis déterminer sa limite.
2. Soit $`w_n=n^2+3\sin n`$. Montrer que $`\lim w_n=+\infty`$.

<details>
<summary><b>Corrections difficiles</b></summary>

**D1.**

1. $`u_1=\frac12\left(2+1\right)=\frac32`$ ; $`u_2=\frac12\left(\frac32+\frac43\right)=\frac{17}{12}\approx1{,}4167`$.

2. $`u_{n+1}-\sqrt2=\dfrac{u_n^2+2-2\sqrt2u_n}{2u_n}=\dfrac{(u_n-\sqrt2)^2}{2u_n}`$.

*Initialisation :* $`u_0=2\ge\sqrt2`$ ✔. *Hérédité :* si $`u_n\ge\sqrt2>0`$, la fraction est $`\ge0`$ donc $`u_{n+1}\ge\sqrt2`$.

3. $`u_{n+1}-u_n=\dfrac{2-u_n^2}{2u_n}\le0`$ car $`u_n^2\ge2`$ : décroissante.

4. Décroissante et minorée par $`\sqrt2`$ : elle converge vers $`\ell\ge\sqrt2`$ avec $`\ell=\frac12\left(\ell+\frac2\ell\right)\iff\ell^2=2`$ donc $`\ell=\sqrt2`$.
</details>

<details>
<summary><b>Corrections difficiles (suite)</b></summary>

**D2.**

1. $`u_1=6-0=6`$ ; $`u_2=12-1=11`$ ; $`u_3=22-2=20`$.

2. *Initialisation :* $`u_0=2^1+0+1=3`$ ✔. *Hérédité :* on suppose $`u_n=2^{n+1}+n+1`$. Alors

$$u_{n+1}=2\left(2^{n+1}+n+1\right)-n=2^{n+2}+n+2=2^{n+2}+(n+1)+1$$

3. $`2^{n+1}\to+\infty`$ donc $`u_n\to+\infty`$.

4. $`v_{n+1}=u_{n+1}-n-2=2u_n-n-n-2=2(u_n-n-1)=2v_n`$ et $`v_0=2`$ : $`v_n=2^{n+1}`$, d'où $`u_n=2^{n+1}+n+1`$.

5.
```python
def rang():
    u = 3
    n = 0
    while u <= 1000:
        u = 2 * u - n
        n = n + 1
    return n
```
Attention à l'ordre : on utilise `n` **avant** de l'incrémenter. Le script renvoie **9** ($`u_8=521`$, $`u_9=1034`$).

**D3.**

1. Pour $`n\ge2`$ : $`n-1\le n+\cos n\le n+1`$ et $`n-1\le n-\sin n\le n+1`$. Donc

$$\frac{n-1}{n+1}\le u_n\le\frac{n+1}{n-1}$$

Les deux bornes tendent vers $`1`$ : par gendarmes, $`u_n\to1`$.

2. $`3\sin n\ge-3`$ donc $`w_n\ge n^2-3`$. Comme $`n^2-3\to+\infty`$, par comparaison $`w_n\to+\infty`$.
</details>

---

## 🔴 Très difficile (style bac)

**TD1.** Soit $`(u_n)`$ définie par $`u_0=\dfrac12`$ et $`u_{n+1}=u_n-u_n^2`$.

1. Montrer que $`0<u_n<1`$ pour tout $`n`$ (récurrence).
2. Montrer que $`(u_n)`$ est décroissante.
3. En déduire qu'elle converge, puis déterminer sa limite.
4. Montrer que $`u_k^2=u_k-u_{k+1}`$ et en déduire $`\displaystyle\sum_{k=0}^{n}u_k^2=\dfrac12-u_{n+1}`$, puis sa limite.
5. Écrire un script qui renvoie le premier $`n`$ tel que $`u_n<0{,}1`$.

<details>
<summary><b>Correction très difficile</b></summary>

1. *Initialisation :* $`u_0=\frac12\in]0;1[`$ ✔. *Hérédité :* si $`0<u_n<1`$, alors $`u_{n+1}=u_n(1-u_n)>0`$ (produit de deux positifs) et $`u_{n+1}<u_n<1`$.

2. $`u_{n+1}-u_n=-u_n^2<0`$ : décroissante.

3. Décroissante et minorée par $`0`$ : elle converge vers $`\ell`$ avec $`\ell=\ell-\ell^2`$, soit $`\ell^2=0`$ : **$`\ell=0`$**.

4. $`u_{k+1}=u_k-u_k^2`$ donne $`u_k^2=u_k-u_{k+1}`$. En sommant (télescopage) :

$$\sum_{k=0}^nu_k^2=\sum_{k=0}^n(u_k-u_{k+1})=u_0-u_{n+1}=\frac12-u_{n+1}\longrightarrow\frac12$$

5.
```python
def rang():
    u = 0.5
    n = 0
    while u >= 0.1:
        u = u - u ** 2
        n = n + 1
    return n
```
Valeurs : $`u_4\approx0{,}1291`$, $`u_5\approx0{,}1124`$, $`u_6\approx0{,}0998<0{,}1`$. Le script renvoie **6**.
</details>

---

# 4. Bilan de séance (auto‑évaluation)

| Compétence | Acquis ? |
|---|---|
| Rédiger une récurrence (3 étapes) | ☐ |
| Lever une forme indéterminée (4 méthodes) | ☐ |
| Gendarmes / comparaison | ☐ |
| $`u_{n+1}=au_n+b`$ (4 étapes) | ☐ |
| $`u_{n+1}=f(u_n)`$ : encadrer, monotonie, limite | ☐ |
| Script Python de seuil | ☐ |

**Devoir pour la prochaine fois :** refaire sans correction F2, M3, D2 et TD1.
