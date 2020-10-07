La moulinette doxyblock permet de s'affranchir de certaines tâches répétitives

et de gagner du temps en générant un motif de commentaire pour chaque fonction non documentée.

exemple:

avant le passage de doxyblock
int srv_init_reactivations(srv_context_t *c)

après le passage de doxyblock
///
/// \fn srv_init_reactivations
/// \brief  [MUST BE COMPLETED] 
/// \param (srv_context_t *c)
/// \return int
///
int srv_init_reactivations(srv_context_t *c)


Le motif auto généré par doxyblock devra ensuite être complété par le développeur et ou rédacteur en précisant la description de la fonction.

Comment obtenir doxyblock

sur un pc linux/ubuntu

git clone https://github.com/gabessolo/doxygen-auto-generate-comment.git  doxyblock

sur FreeBsd il est nécessaire d'installer préalablement

graphviz et webdot

1ère méthode:

pkg update

pkg upgrade

pkg install graphviz

pkg install webdot


2éme méthode

pkg update

pkg upgrade

git clone http://gitlab.com/graphviz/graphviz/

git clone http://gitlab.com/graphviz/webdot/

cd graphviz

./autogen.sh

./configure

make

make install

idem pour webdot


Comment compiler et installer doxyblock

cd doxyblock/doxygen/build

cmake -G "Unix Makefiles"  ..

make

sudo make install

Comment utiliser doxyblock

cd ~/doxygen-auto-generate-comment/doxyfile

./main

Comment fonctionne doxyblock

    doxyblock consulte doxygen afin d'extraire tous les items non documentées
    doxyblock  produit pour chaque fichier .c  une copie .002
    chaque copie .002 contient un commentaire auto généré placé devant chaque fonction non documenté

Comment est construit doxyblock

doxyblock 0.1 est une version modifié de doxygen 1.9.0

le script main est le point d'entrée.
Détails

script main make_docu2.sh

script clean clean.sh

script rename rename.sh
comment consulter

file:///~/report/firmware-autogen-doxy/doxyfile/html

Remarque

doxygen*  est une version patché de la version 1.9.0.