### ### ****TRAVAUX DE RECHERCHE :****
_KUBERNETES /DOKERS_

I-	Présentation
Avant de parler de  parler de KUBERNETES et DOCKER il faudrait aborder la notion de conteneur.
Un conteneur est une enveloppe virtuelle qui permet de packager une application avec tous les éléments dont elle a besoin pour fonctionner : fichiers source, runtime, librairies, outils et fichiers. Ils sont packagés en un ensemble cohérent et prêt à être déployé sur un serveur et son système d’exploitation. Un conteneur est donc une  boîte qui va être intégralement isolée du système d’exploitation dans laquelle on installera une application ainsi que toutes les librairies nécessaires au bon fonctionnement de celle-ci. Il sera alors facile de distribuer son application qui ne sera pas dépendante du système d’exploitation. Cette technologie a été développée sur une base Linux, mais est maintenant disponible pour  disponible sous Windows Server.
II-	DOCKERS
Docker est un système de virtualisation par conteneur visant juste à faire tourner une application ou un service, il est  en partie proposée en open source (sous licence Apache 2.0) par une société américaine, également appelée Docker, qui a été lancée par un Français : Solomon Hykes
Docker est un logiciel libre permettant facilement de lancer des applications dans des conteneurs logiciels. Selon la firme de recherche sur l'industrie 451 Research, « Docker est un outil qui peut empaqueter une application et ses dépendances dans un conteneur isolé, qui pourra être exécuté sur n'importe quel serveur ». Il ne s'agit pas de virtualisation, mais de conteneurisation, une forme plus légère qui s'appuie sur certaines parties de la machine hôte pour son fonctionnement. Cette approche permet d'accroître la flexibilité et la portabilité d’exécution d'une application, laquelle va pouvoir tourner de façon fiable et prédictible sur une grande variété de machines hôtes, que ce soit sur la machine locale, un Cloud privé ou public.
Contrairement aux machines virtuelles traditionnelles, un conteneur Docker n'inclut pas de système d'exploitation, mais s'appuie au contraire sur les fonctionnalités du système d’exploitation fournies par la machine hôte
II.1-      AVANTAGES
•	La technologie de conteneur de Docker peut être utilisée pour étendre des systèmes distribués de façon qu'ils s'exécutent de manière autonome depuis une seule machine physique ou une seule instance par nœud. Cela permet aux nœuds d'être déployés au fur et à mesure que les ressources sont disponibles
•	es containers Docker sont légers. Basculer d'un environnement de développement ou de test à un environnement de production peut donc se faire rapidement.
•	Les containers Docker étants portables d'une infrastructure à l'autre, il devient possible  de réaliser du mirroring d'application et de l'équilibrage de charge entre clouds, une  continuité d'activité entre clouds , voire même décider de la reprise d'un projet par un autre fournisseur cloud.
•	Il permet d’agir comme un serveur dédié virtuel : c’est-à-dire  héberger des services sur un même serveur physique tout en les isolant les uns des autres. Un conteneur permet d'isoler chaque service : le serveur web, la base de données, une application peuvent être exécutée de façon indépendante dans leur conteneur dédié, contenant uniquement les dépendances nécessaires. Chaque conteneur est relié par des réseaux virtuels. Il est possible de monter des volumes de disque de la machine hôte dans un conteneur.
•	La virtualisation traditionnelle permet, via un hyperviseur, de simuler une ou plusieurs machines physiques, et les exécuter sous forme de machines virtuelles (VM) sur un serveur ou un terminal. Ces VM intègrent elles-mêmes un OS sur lequel les applications qu'elles contiennent sont exécutées. Ce n'est pas le cas du container. Le container fait en effet directement appel à l'OS de sa machine hôte pour réaliser ses appels système et exécuter ses applications.

II.2-      INCONVENIENTS
•	Un conteneur est cependant moins figé qu'une machine virtuelle en termes de taille de disque et de ressources allouées.
•	les conteneurs s'exécutent sur un système d’exploitation et partagent la majeure partie du noyau sous-jacent ainsi qu'un grand nombre de fichiers binaires et de bibliothèques. les dépendances imposées aux conteneurs peuvent limiter la portabilité entre serveurs.
•	Les  conteneurs ne repose que sur un seul système d’exploitation, la diversification des systèmes d’exploitation n’est pas possible avec la conteneurisation, où est plus compliquée à mettre en place .

III-	DOCKERS
    III.1-     PRESENTATION
Kubernetes, (k8s ) ou encore « kube », conçu à l'origine par Google et offert à la Cloud Native Computing Foundation. C’est une plateforme Open Source qui automatise l'exploitation des conteneurs Linux.
En d'autres termes, Kubernetes nous  aide à gérer facilement et efficacement des clusters au sein desquels vous aurez rassemblé des groupes d'hôtes exécutant des conteneurs Linux. Ces clusters peuvent couvrir des hôtes situés dans des clouds publics, privés ou hybrides.
À l'origine, la plateforme Kubernetes a été développée et conçue par des ingénieurs chez Google. Google était l'un des premiers contributeurs aux technologies de conteneurs Linux, et a d'ailleurs expliqué publiquement que tout dans l'entreprise fonctionnait dans des conteneurs (il s'agit de la technologie à la base des services cloud de Google). 
L’architecture est la suivante : nous avons  Kubernetes Master qui est le serveur contrôlant les nodes : ce sont des nœuds esclaves et ce sont des machines hébergeant les hôtes Docker qui exécutent les tâches qui leur sont assignées. Au sein d’un node tourne un pod. Le pod est un environnement d’exécution d’un ou plusieurs conteneur(s) Docker. C’est le master qui va dire quel node va faire tourner un pod non ordonnancé en se basant sur la disponibilité des ressources. Le master gère l’utilisation des ressources sur chaque node afin de s’assurer que la charge de travail n’est pas en excès par rapport au ressource disponible. Pour accomplir cet objectif, l’ordonnanceur doit connaître les ressources disponibles et celles actuellement assignées sur les serveurs. Et c’est cette information qui est apporté par kubelet. Kubelet est un composant exécuté sur des nœuds et qui s’assure que les conteneurs définis ont démarré et fonctionnent comme prévus lors de leur conception. Si un nœud tombe par exemple, c’est Kubelet qui va le signaler au master.

III.1-   AVANTAGES
•	Kubernetes qui va apporter l’orchestration et la gestion des conteneurs sur des clusters de serveurs
•	Kubernetes permet ainsi de prendre en charge plusieurs kernel et pouvoir gérer les conteneurs sur ces différents serveurs hôtes Linux (qu’ils soient physiques ou virtuel d’ailleurs). Ces clusters peuvent couvrir des hôtes situés dans des clouds publics, privés ou hybrides
•	Avec Kubernetes le développeur n’a plus à s’occuper de la gestion des VM, il
accède directement  à son environnement d’exécution (qui est le conteneur) pour y déployer son code, et c’est kubernetes qui s’occupe des  couches d’infrastructures sous-jacentes.
•	Permet de créer des services applicatifs (que ce soit front end ou backend) et ceci sur plusieurs conteneurs, planifie l’exécution de ces conteneurs dans un cluster, assure leur monitoring

III.2-   AVANTAGES
•	il n’est pas simple de maintenir une infrastructure comme kubernetes en production.

IV-	RELATIONS ENTRE KUBERNETES ET DOCKERS
Comme mentionné précédemment, Docker et Kubernetes travaillent à différents niveaux.  Kubernetes peut s’intégrer au moteur Docker pour coordonner la planification et l’exécution des conteneurs Docker sur Kubelets . Lorsqu'ils sont utilisés ensemble, Docker et Kubernetes sont d'excellents outils pour développer une architecture cloud moderne, mais ils sont fondamentalement différents.  En réalité, ils ne sont pas directement comparables, ont des racines différentes et résolvent des problèmes différents. Docker est une plate-forme et un outil permettant de créer, de distribuer et d’exécuter des conteneurs Docker. Il offre son propre outil de clustering natif qui peut être utilisé pour orchestrer et planifier des conteneurs sur des clusters de machines. Kubernetes est un système d’orchestration de conteneurs pour les conteneurs Docker.

