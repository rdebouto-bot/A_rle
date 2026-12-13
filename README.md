# RLE : compression et décompression en C

Programme en C qui compresse et décompresse du texte avec l'algorithme
RLE (Run-Length Encoding) : une suite de caractères identiques est
remplacée par le nombre de répétitions suivi du caractère.

Projet réalisé pendant ma formation Big Data & IA à l'IMeN.

## Exemple

```
aaabbc  ->  3a2b1c
```

## Utilisation

Le programme reçoit deux arguments : le mode et le texte.

```
./rle compress "aaabbc"
./rle decompress "texte"
```

Sans arguments, il affiche un message d'aide et s'arrête.

Avec Code::Blocks : ouvrir `A_rle.cbp`, puis menu Project →
Set programs' arguments pour saisir le mode et le texte, et F9 pour lancer.

## Organisation du code

| Fichier | Rôle |
|---|---|
| `main.c` | Lecture des arguments et choix du mode |
| `ft_rle_compress.c` | Compression |
| `ft_rle_decompress.c` | Décompression |
| `ft_is_digit.c` | Teste si un caractère est un chiffre |
| `ft_strlen.c` | Calcule la longueur d'une chaîne |
| `rle.h` | Déclarations des fonctions |

## Ce que j'ai appris

- Lire des arguments en ligne de commande (`argc` / `argv`)
- Gérer les erreurs avec un message d'aide
- Manipuler des chaînes de caractères
- Découper un programme en petites fonctions
