# gamesPC

## Les dades originals
El dataset que es tractarà és (Games de Hakob Sukiasyan)\url{https://www.kaggle.com/sukiasyan/pc-games}. No hi ha una descripció del dataset, però els noms dels camps són prou clars per tenir una certa idea de la informació que contenen. Tampoc no es sab  la qualitat de les dades, de la fiabilitat de les fonts utilitzades ni de la seva cobertura.

Cada fila representa la ventes d'un vídeo joc. 

El dataset inicial té 16719 files i 16 columnes. Les columnes presents són "Name", "Genre", "EU_Sales", "Global_Sales", "User_Score", "Rating", "Platform", "Publisher", "JP_Sales", "Critic_Score", "User_Count", "Year_of_Release", "NA_Sales", "Other_Sales", "Critic_Count", "Developer"


## Objectius
Es vol saber quin ha estat el gènere preferit segons cada any de llançament. Es vol respondre conjuntament i per plataformes. També es vol tenir un coneixement general de les vendes per gènere i plataforma.

## Fitxers
### read.r
Hi ha una funció per carregar les dades i preparar-les. Bàsicament elimina les columnes que no s'empraran i treu files amb dades no vàlides

### clean.R
Corregeix una dada, esborra els únics tres jocs de 2017 i agrupa tots els jocs des de 1980 a 1994.

### codi.r
Hi ha tota la resta del codi, emprat per fer el doc.pdf


### outputs

#### gamesg1.csv
Per a cada gènere (en columnes) i any (en files) hi ha les vendes. També hi ha una columna amb la suma total de vendes. Els anys van des de 1980 fins a 2016 però s'han agrupat 1980-1994.

#### games1.csv
Hi ha les vendes per a cada gènere (en columnes) i cada any i plataforma (dues primeres files). Els anys van des de 1980 fins a 2016 però s'han agrupat 1980-1994

#### res.csv
En aquest fitxer hi ha, per a cada línia, la plataforma, l'any en que començen a llançar-se jocs, l'últim any en que s'enllancen i el gènere més popular d'aquell any

## Autor
Guillem LLuch Moll