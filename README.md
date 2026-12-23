# Vacances — Séance 1 : Récurrence, suites et limites de suites

**Date :** mercredi 23 décembre, 19h
**Programme :** TG‑02, TG‑03, DM 1 (récurrence et suites) + TG‑26 à 31, DM 7 et 8 (limites de suites)
**Objectif du trimestre :** passer de 7,5 à 12 de moyenne, bac blanc fin janvier

> Cette séance suit les intitulés de ton planning. Je n'ai pas les feuilles TG‑02, 03 et 26 à 29 sous les yeux : si une notion de ces feuilles manque, dis‑le‑moi et je l'ajoute.

## Déroulé conseillé (2 h)

| Durée | Contenu |
|---|---|
| 20 min | Fiche règles (partie 1) |
| 10 min | Astuces (partie 2) |
| 20 min | Exercices faciles |
| 30 min | Exercices moyens |
| 25 min | Exercices difficiles |
| 15 min | Très difficile (type bac) |

---

# 1. Fiche règles

## 1.1 Raisonnement par récurrence

> **Initialisation :** vérifier $\mathcal P(n_0)$.
> **Hérédité :** on suppose $\mathcal P(n)$ vraie pour un $n\ge n_0$ **fixé**, on démontre $\mathcal P(n+1)$.
> **Conclusion :** « par récurrence, $\mathcal P(n)$ est vraie pour tout $n\ge n_0$ ».

## 1.2 Variations d'une suite

- $u_{n+1}-u_n\ge0$ pour tout $n$ : **croissante** ; $\le0$ : **décroissante**.
- Si $u_n>0$ : comparer $\dfrac{u_{n+1}}{u_n}$ à $1$.
- Par récurrence : montrer $u_{n+1}\ge u_n$ en partant de $u_n\ge u_{n-1}$ et en appliquant $f$ croissante.

## 1.3 Limites : règles

$$\lim n=+\infty\qquad\lim\frac1n=0\qquad\lim q^n=\begin{cases}+\infty&q>1\\0&-1<q<1\\\text{pas de limite}&q\le-1\end{cases}$$

Formes indéterminées :

$$+\infty-\infty\qquad\frac\infty\infty\qquad0\times\infty\qquad\frac00$$

## 1.4 Théorèmes sur les limites

- **Comparaison :** $u_n\ge v_n$ à partir d'un rang et $v_n\to+\infty$ $\Rightarrow$ $u_n\to+\infty$ (de même avec $\le$ et $-\infty$).
- **Gendarmes :** $v_n\le u_n\le w_n$ et $v_n,w_n\to\ell$ $\Rightarrow$ $u_n\to\ell$.
- **Convergence monotone :** toute suite **croissante majorée** converge ; toute suite **décroissante minorée** converge. (Toute suite croissante non majorée tend vers $+\infty$.)
- **Passage à la limite :** si $u_{n+1}=f(u_n)$, $f$ continue et $u_n\to\ell$, alors $\ell=f(\ell)$.

## 1.5 Suites $u_{n+1}=au_n+b$

$$\ell=\frac b{1-a}\qquad v_n=u_n-\ell\text{ géométrique de raison }a\qquad u_n=\ell+(u_0-\ell)a^n$$

Converge vers $\ell$ si $|a|<1$.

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

# 2. 💡 Astuces : les exercices qui reviennent

### Astuce 1 — Démontrer une formule explicite par récurrence
Écrire d'abord la formule **au rang $n+1$** (ce qu'on veut), puis partir de $u_{n+1}=f(u_n)$ et **remplacer $u_n$ par la formule** (hypothèse). Le calcul doit retomber sur le côté droit.

### Astuce 2 — Démontrer une inégalité par récurrence
Partir de l'hypothèse, **multiplier ou additionner** pour arriver à $u_{n+1}$, puis finir par une inégalité évidente (« car $n\ge0$ »).

### Astuce 3 — Divisibilité
Écrire $a^{n+1}-b=a\,(a^n-b)+\text{un multiple}$. Exemple : $4^{n+1}-1=4(4^n-1)+3$.

### Astuce 4 — Quelle méthode pour quelle limite ?

| Forme | Réflexe |
|---|---|
| $+\infty-\infty$ avec polynôme | factoriser le terme dominant |
| $+\infty-\infty$ avec racines | quantité conjuguée |
| $\frac\infty\infty$ avec $a^n,b^n$ | diviser par la plus grande base |
| terme oscillant ($\sin n$, $(-1)^n$) | gendarmes |
| « plus grand qu'une suite qui diverge » | comparaison |

### Astuce 5 — Suite $u_{n+1}=f(u_n)$ : toujours dans cet ordre
1. **Encadrer** (récurrence), 2. **monotonie** ($u_{n+1}-u_n$ factorisé), 3. **convergence** (théorème), 4. **limite** ($\ell=f(\ell)$, rejeter la solution hors de l'encadrement).

### Astuce 6 — Factoriser $u_{n+1}^2-u_n^2$
Avec $u_{n+1}=\sqrt{g(u_n)}$ : calculer $u_{n+1}^2-u_n^2=g(u_n)-u_n^2$ et **factoriser** (souvent $(a-u_n)(u_n+b)$). Le signe est alors immédiat.

### Astuce 7 — Python
- Seuil : `while` sur la condition **contraire**, compteur, `return` hors de la boucle.
- En cas de doute : **tester à la main** les 2 ou 3 premiers tours.

---

# 3. Exercices

## 🟢 Niveau facile

**F1.** Déterminer les limites :

- a) $\dfrac{4n-1}{2n+3}$
- b) $-n^2+5n$
- c) $3+\left(\dfrac23\right)^n$
- d) $\dfrac{\sqrt n}{n}$
- e) $\dfrac{(-1)^n}{n}$ (gendarmes)

**F2.** $u_0=2$ et $u_{n+1}=u_n+2n+1$. Montrer par récurrence que $u_n=n^2+2$.

**F3.** Montrer par récurrence que $3^n\ge2n+1$ pour tout $n\in\mathbb N$.

**F4.** Une quantité vaut $100$ et augmente de $10\,\%$ à chaque étape. Écrire une fonction Python qui renvoie la première étape où elle dépasse $200$. Donner le résultat.

<details>
<summary><b>Corrections faciles</b></summary>

**F1.**

- a) $\dfrac{4n-1}{2n+3}=\dfrac{4-\frac1n}{2+\frac3n}\to2$.
- b) $-n^2+5n=-n^2\left(1-\frac5n\right)\to-\infty$.
- c) $\left(\frac23\right)^n\to0$ donc la limite est $3$.
- d) $\dfrac{\sqrt n}{n}=\dfrac1{\sqrt n}\to0$.
- e) $-\dfrac1n\le\dfrac{(-1)^n}{n}\le\dfrac1n$ et les deux bornes tendent vers $0$ : par gendarmes, la limite est $0$.

**F2.**

*Initialisation :* $u_0=2=0^2+2$ ✔.

*Hérédité :* on suppose $u_n=n^2+2$. Alors

$$u_{n+1}=u_n+2n+1=n^2+2+2n+1=(n+1)^2+2$$

*Conclusion :* $u_n=n^2+2$ pour tout $n$.

**F3.**

*Initialisation :* $3^0=1\ge1$ ✔.

*Hérédité :* on suppose $3^n\ge2n+1$. Alors $3^{n+1}=3\times3^n\ge6n+3\ge2n+3=2(n+1)+1$ car $4n\ge0$.

*Conclusion :* l'inégalité est vraie pour tout $n$.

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

$1{,}1^n>2\iff n>\dfrac{\ln2}{\ln1{,}1}\approx7{,}27$. La fonction renvoie **8** ($100\times1{,}1^7\approx194{,}9$ et $100\times1{,}1^8\approx214{,}4$).
</details>

---

## 🟡 Niveau moyen

**M1.** Déterminer :

- a) $\sqrt{n^2+n+1}-n$
- b) $\dfrac{n^2+(-1)^n}{n^2+1}$
- c) $n-\sqrt n$
- d) $\dfrac{3^n+2^n}{3^n-2^n}$

**M2.** Montrer par récurrence que $4^n-1$ est divisible par $3$ pour tout $n$.

**M3.** $u_0=0$ et $u_{n+1}=\sqrt{2u_n+3}$.

1. Montrer que $0\le u_n\le3$ pour tout $n$.
2. Montrer que $(u_n)$ est croissante.
3. En déduire que $(u_n)$ converge et déterminer sa limite.
4. Écrire une fonction Python qui renvoie le premier rang tel que $3-u_n<10^{-3}$.

**M4.** $u_0=1$ et $u_{n+1}=3u_n-4$. Calculer $\ell$ (solution de $\ell=3\ell-4$), poser $v_n=u_n-\ell$, exprimer $u_n$ puis sa limite.

**M5.** On pose $u_n=\left(\dfrac12\right)^n$ et $S_n=u_0+u_1+\dots+u_n$. Calculer $S_n$ puis écrire un script qui renvoie le premier $n$ tel que $S_n>1{,}99$.

<details>
<summary><b>Corrections moyennes</b></summary>

**M1.**

a)

$$\sqrt{n^2+n+1}-n=\frac{n+1}{\sqrt{n^2+n+1}+n}=\frac{1+\frac1n}{\sqrt{1+\frac1n+\frac1{n^2}}+1}\longrightarrow\frac12$$

b) Comme $-1\le(-1)^n\le1$ :

$$\frac{n^2-1}{n^2+1}\le\frac{n^2+(-1)^n}{n^2+1}\le\frac{n^2+1}{n^2+1}=1$$

Le minorant tend vers $1$ ; par gendarmes la limite est $1$.

c) $n-\sqrt n=n\left(1-\frac1{\sqrt n}\right)\to+\infty$.

d) On divise par $3^n$ : $\dfrac{1+\left(\frac23\right)^n}{1-\left(\frac23\right)^n}\to1$.

**M2.**

*Initialisation :* $4^0-1=0$, divisible par $3$ ✔.

*Hérédité :* on suppose $4^n-1=3k$ ($k$ entier). Alors

$$4^{n+1}-1=4\cdot4^n-1=4(3k+1)-1=12k+3=3(4k+1)$$

qui est divisible par $3$.

*Conclusion :* vrai pour tout $n$.

**M3.**

1. *Initialisation :* $u_0=0\in[0;3]$ ✔. *Hérédité :* si $0\le u_n\le3$, alors $3\le2u_n+3\le9$ et, la racine étant croissante, $\sqrt3\le u_{n+1}\le3$, donc $0\le u_{n+1}\le3$.

2. $u_{n+1}^2-u_n^2=2u_n+3-u_n^2=(3-u_n)(u_n+1)\ge0$ d'après 1. Comme $u_n,u_{n+1}\ge0$, on a $u_{n+1}\ge u_n$ : croissante.

3. Croissante et majorée par $3$ : elle converge vers $\ell\in[0;3]$. Par continuité de la racine, $\ell=\sqrt{2\ell+3}$, soit $\ell^2-2\ell-3=0\iff(\ell-3)(\ell+1)=0$. Comme $\ell\ge0$ : **$\ell=3$**.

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
La fonction renvoie **8** ($u_8\approx2{,}99935$).

**M4.** $\ell=3\ell-4\iff2\ell=4\iff\ell=2$. $v_n=u_n-2$ : $v_{n+1}=3u_n-4-2=3(u_n-2)=3v_n$, avec $v_0=-1$ :

$$v_n=-3^n\qquad u_n=2-3^n\longrightarrow-\infty$$

(Ici $a=3>1$ : pas de convergence.)

**M5.**

$$S_n=\frac{1-\left(\frac12\right)^{n+1}}{1-\frac12}=2-\left(\frac12\right)^n$$

$S_n>1{,}99\iff\left(\frac12\right)^n<0{,}01\iff n>6{,}64$.

```python
def seuil():
    n = 0
    S = 1
    while S <= 1.99:
        n = n + 1
        S = S + 0.5 ** n
    return n
```

La fonction renvoie **7** ($S_6=1{,}984375$ et $S_7\approx1{,}9922$).
</details>

---

## 🟠 Niveau difficile

**D1 (méthode de Héron).** $u_0=2$ et $u_{n+1}=\dfrac12\left(u_n+\dfrac2{u_n}\right)$.

1. Calculer $u_1$ et $u_2$.
2. Montrer que $u_{n+1}-\sqrt2=\dfrac{(u_n-\sqrt2)^2}{2u_n}$ et en déduire que $u_n\ge\sqrt2$ pour tout $n$ (récurrence).
3. Montrer que $(u_n)$ est décroissante.
4. Conclure à la convergence et déterminer la limite.

**D2 (suite auxiliaire).** $u_0=3$ et $u_{n+1}=2u_n-n$.

1. Calculer $u_1$, $u_2$, $u_3$.
2. Montrer par récurrence que $u_n=2^{n+1}+n+1$.
3. En déduire $\lim u_n$.
4. Retrouver ce résultat en posant $v_n=u_n-n-1$ (montrer que $(v_n)$ est géométrique).
5. Écrire un script qui renvoie le premier rang tel que $u_n>1000$.

**D3 (limites et comparaison).** On pose $u_n=\dfrac{n+\cos n}{n-\sin n}$ pour $n\ge2$.

1. Encadrer $u_n$ puis déterminer sa limite.
2. Soit $w_n=n^2+3\sin n$. Montrer que $\lim w_n=+\infty$.

<details>
<summary><b>Corrections difficiles</b></summary>

**D1.**

1. $u_1=\frac12\left(2+1\right)=\frac32$ ; $u_2=\frac12\left(\frac32+\frac43\right)=\frac{17}{12}\approx1{,}4167$.

2. $u_{n+1}-\sqrt2=\dfrac{u_n^2+2-2\sqrt2u_n}{2u_n}=\dfrac{(u_n-\sqrt2)^2}{2u_n}$.

*Initialisation :* $u_0=2\ge\sqrt2$ ✔. *Hérédité :* si $u_n\ge\sqrt2>0$, la fraction est $\ge0$ donc $u_{n+1}\ge\sqrt2$.

3. $u_{n+1}-u_n=\dfrac{2-u_n^2}{2u_n}\le0$ car $u_n^2\ge2$ : décroissante.

4. Décroissante et minorée par $\sqrt2$ : elle converge vers $\ell\ge\sqrt2$ avec $\ell=\frac12\left(\ell+\frac2\ell\right)\iff\ell^2=2$ donc $\ell=\sqrt2$.
</details>

<details>
<summary><b>Corrections difficiles (suite)</b></summary>

**D2.**

1. $u_1=6-0=6$ ; $u_2=12-1=11$ ; $u_3=22-2=20$.

2. *Initialisation :* $u_0=2^1+0+1=3$ ✔. *Hérédité :* on suppose $u_n=2^{n+1}+n+1$. Alors

$$u_{n+1}=2\left(2^{n+1}+n+1\right)-n=2^{n+2}+n+2=2^{n+2}+(n+1)+1$$

3. $2^{n+1}\to+\infty$ donc $u_n\to+\infty$.

4. $v_{n+1}=u_{n+1}-n-2=2u_n-n-n-2=2(u_n-n-1)=2v_n$ et $v_0=2$ : $v_n=2^{n+1}$, d'où $u_n=2^{n+1}+n+1$.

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
Attention à l'ordre : on utilise `n` **avant** de l'incrémenter. Le script renvoie **9** ($u_8=521$, $u_9=1034$).

**D3.**

1. Pour $n\ge2$ : $n-1\le n+\cos n\le n+1$ et $n-1\le n-\sin n\le n+1$. Donc

$$\frac{n-1}{n+1}\le u_n\le\frac{n+1}{n-1}$$

Les deux bornes tendent vers $1$ : par gendarmes, $u_n\to1$.

2. $3\sin n\ge-3$ donc $w_n\ge n^2-3$. Comme $n^2-3\to+\infty$, par comparaison $w_n\to+\infty$.
</details>

---

## 🔴 Très difficile (style bac)

**TD1.** Soit $(u_n)$ définie par $u_0=\dfrac12$ et $u_{n+1}=u_n-u_n^2$.

1. Montrer que $0<u_n<1$ pour tout $n$ (récurrence).
2. Montrer que $(u_n)$ est décroissante.
3. En déduire qu'elle converge, puis déterminer sa limite.
4. Montrer que $u_k^2=u_k-u_{k+1}$ et en déduire $\displaystyle\sum_{k=0}^{n}u_k^2=\dfrac12-u_{n+1}$, puis sa limite.
5. Écrire un script qui renvoie le premier $n$ tel que $u_n<0{,}1$.

<details>
<summary><b>Correction très difficile</b></summary>

1. *Initialisation :* $u_0=\frac12\in]0;1[$ ✔. *Hérédité :* si $0<u_n<1$, alors $u_{n+1}=u_n(1-u_n)>0$ (produit de deux positifs) et $u_{n+1}<u_n<1$.

2. $u_{n+1}-u_n=-u_n^2<0$ : décroissante.

3. Décroissante et minorée par $0$ : elle converge vers $\ell$ avec $\ell=\ell-\ell^2$, soit $\ell^2=0$ : **$\ell=0$**.

4. $u_{k+1}=u_k-u_k^2$ donne $u_k^2=u_k-u_{k+1}$. En sommant (télescopage) :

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
Valeurs : $u_4\approx0{,}1291$, $u_5\approx0{,}1124$, $u_6\approx0{,}0998<0{,}1$. Le script renvoie **6**.
</details>

---

# 4. Bilan de séance (auto‑évaluation)

| Compétence | Acquis ? |
|---|---|
| Rédiger une récurrence (3 étapes) | ☐ |
| Lever une forme indéterminée (4 méthodes) | ☐ |
| Gendarmes / comparaison | ☐ |
| $u_{n+1}=au_n+b$ (4 étapes) | ☐ |
| $u_{n+1}=f(u_n)$ : encadrer, monotonie, limite | ☐ |
| Script Python de seuil | ☐ |

**Devoir pour la prochaine fois :** refaire sans correction F2, M3, D2 et TD1.
