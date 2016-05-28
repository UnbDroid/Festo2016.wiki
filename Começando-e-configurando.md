#Começando

O Robotino é um robô criado pela [Festo](http://www.festo-didactic.com/int-en/services/robotino/?fbid=aW50LmVuLjU1Ny4xNy4zNC4xMTY4) para ajudar no ensino da robótica. O Robotino do laboratório é a 1 versão e foi produzido em 2007. O [manual](https://github.com/UnbDroid/Festo2016/blob/master/CD/544305_Robotino_DEEN.pdf) se encontra na pasta CD no github. 

Ele pode ser programado através de um software próprio, o [Robotino View](http://www.festo-didactic.com/int-en/services/robotino/programming/robotino-view/?fbid=aW50LmVuLjU1Ny4xNy4zNC4xNDI2), ou então através de uma gama de [outras linguagens](http://www.festo-didactic.com/int-en/services/robotino/programming/?fbid=aW50LmVuLjU1Ny4xNy4zNC4xNDI1). 

A linguagem escolhida para programação foi [c++](http://wiki.openrobotino.org/index.php?title=Cpp). Para poder usá-la existe uma API. Versões mais novas utilizam a [RobotinoAPI2](http://wiki.openrobotino.org/index.php?title=API2), porém o Robotino versão antiga e é compatível apenas com a [OpenRobotinoAPI](http://wiki.openrobotino.org/index.php?title=OpenRobotinoAPI). A documentação dessa API pode ser encontrada [aqui](http://doc.openrobotino.org/documentation/OpenRobotinoAPI/1/doc/).

Além disso, existe um [simulador](http://www.festo-didactic.com/int-en/learning-systems/software-e-learning/robotino-sim-view/robotino-sim.htm?fbid=aW50LmVuLjU1Ny4xNy4xOC4xMjE5LjczMjg) que funciona com o Robotino View, e com a OpenRobotinoAPI. Agora será ensinado algumas maneiras de instalar a API, como configurar corretamente e como rodar o código tanto no robô como no simulador.

#Instalando a API
Serão ensinadas 2 maneiras de instalar a API, uma simplesmente usando uma maquina virtual já pronta, e outra instalando do zero. Uma recomendação é utilizar o [Ubuntu 12.04 LTS](http://www.ubuntu.com/download/alternative-downloads). Mas é necessário, **independente da versão do Ubuntu**, que ele seja de **32 bits**.

*A API também pode ser instalada no Windows, mas esse tipo de instalação não será abordada aqui (talvez algo para se fazer no futuro)*

##Maneira 1
1. Primeiramente deve-se instalar uma máquina virtual de sua preferência. Recomenda-se utilizar a da [Oracle Virtual Box](https://www.virtualbox.org/). 
2. Depois basta importar a máquina virtual [aqui](https://drive.google.com/open?id=0B-miZmAunwnvT2hhcGZPSzVyNUk) presente.
Pronto, agora é só importar ela para o Oracle Virtual Box (ou outra de sua preferência). Ela já está toda pronta e configurada para uso.

*A senha da máquina é 123456*