![](https://psmedia.playstation.com/is/image/psmedia/crash-bandicoot-n-sane-trilogy-character-two-column-03-ps4-eu-05jul17?$TwoColumn_Image$)

# Langage & technologie

L’intégralité du jeu ainsi que du launcher et du driver ont été développé en Java. 

Java a été pendant des années dans le Top 3 des langages les plus utilisé en entreprise pour la conception de logiciel (il les d’ailleurs encore). 

C'est points forts :
- orienté objet
- gère très bien le multithreading
- il est indépendant de la machine (gros point fort) ! 

Concrètement, cela signifie que nous n’avons pas besoins de nous préoccuper du système sur lequel le jeu pourra ou non être exécuté, il suffit juste d’avoir Java d’installer sur son PC et le tour est joué.

LWJGL est une bibliothèque Java qui permet un accès multiplateforme aux API natives les plus courantes, utiles au développement d'applications graphiques (OpenGL, Vulkan), audio (OpenAL) et de calcul parallèle (OpenCL). Cet accès est direct et très performant, mais il est également enveloppé dans une couche de sécurité et de convivialité, adaptée à l'écosystème Java.

LWJGL est une technologie habilitante et fournit un accès de bas niveau. Il ne s'agit pas d'un cadre et ne fournit pas d'utilitaires de plus haut niveau que ce que les bibliothèques natives exposent. Les programmeurs débutants sont donc encouragés à essayer l'un des cadres ou moteurs de jeu qui utilisent LWJGL, avant de travailler directement avec la bibliothèque.

Nous utilisons aussi Slick 2D qui nous permet de rendre du texte à l'écran avec des typographies personnalisé.