Procedura per installare golang in CentOS-7:

> Nel presente documento si installa la versione 1.14.2. Per l'elenco completo ed aggiornato delle releases visitare la pagina: [Go Downloads](https://golang.org/dl/).

* wget https://dl.google.com/go/go1.14.2.linux-amd64.tar.gz
* sudo tar -C /usr/local -xzf go1.14.2.linux-amd64.tar.gz
* sudo nano /etc/profile
```
export PATH=$PATH:/usr/local/go/bin
```
* source /etc/profile

##### Testare l'installazione
* mkdir ~/gotest
* cd gotest
* nano gotest.go
```
package main

import "fmt"

func main() {
    fmt.Printf("Mandi!!\n")
}
```
* go build
* ./gotest
> Output: Mandi!!

