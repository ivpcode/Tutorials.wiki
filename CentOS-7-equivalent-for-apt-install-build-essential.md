Curiosando all'interno del pacchetto l'equivalente in CentOS-7 è (praticamente):
```
sudo yum install gcc gcc-c++ make 
```

<br>

#### Procedura di indagine:
* wget http://ftp.br.debian.org/debian/pool/main/b/build-essential/build-essential_12.8_amd64.deb
* ar build-essential_12.8_amd64.deb
> A questo punto abbiamo 3 files:
> * debian-binary => indica la versione del file deb
> * control.tar.gz => file compresso che indica il checksum md5 e la control directory di build del deb
> * data.tar.xz => file compresso che contiene la lista dei pacchetti da installare
* tar -xvf data.tar.xz
* nano ./usr/share/build-essential/list
> Se osserviamo la lista pacchetti si hanno solo i seguenti pacchetti applicabili a CentOS-7 (Amd64):
> * gcc
> * g++
> * make
