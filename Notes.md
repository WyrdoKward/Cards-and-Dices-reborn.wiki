# Unity
- Axe vertical = Y
- Ctrl + move : déplace avec un snap de 1 en 1 unité de scale (paramétrable dans Edit/Snap settings)
- Grille : 
    - Grid Layout GO => Tiles GO ctrl+D, vont s'aligner d'elles même selon la taille du transform
    - Chaque Tile aura un script pour gérer le snap lors du dragNdrop
- 1 Scale correspondra à la largeur d'une carte (ou d'une Tile, voir si on peut mettre un spacing entre les tiles)
    - Cartes carrées si + simple.
    - Dimensionner la table avec un grid layout pour donner la taille totale selon le nombre de cartes affichées voulues