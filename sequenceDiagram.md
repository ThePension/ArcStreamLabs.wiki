## Threads pour le buffer circulaire

![Threads_sequence](uploads/808dcbb9cb64f13f2af89c8a86c02b9e/Threads_sequence.png)

## Accès au buffer circulaire

**Complément d'information** : Il y a deux manières de gérer l'écriture dans un buffer circulaire plein (override ou wait). Nous avons choisi l'option où l'on écrit par dessus la dernière donnée existante.<br>
De plus, il est important de mettre à jour le pointeur de lecture du buffer afin d'éviter que la prochaine donnée qui sera lue soit la donnée qui vient d'être insérée et non celle qui devait normalement être lue.

![CircularBuffer_Access_Sequence](uploads/2f54d031edb469a127be509fc8d3ce15/CircularBuffer_Access_Sequence.png)