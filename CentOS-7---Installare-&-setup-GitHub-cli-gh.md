### Procedura install e setup

* wget https://github.com/cli/cli/releases/download/v1.9.2/gh_1.9.2_linux_amd64.rpm
* sudo yum install -y gh_1.9.2_linux_amd64.rpm
* gh auth login
> Selezionare: GitHub.com => HTTPS => Authenticate Git with your GitHub credentials => Login with a web Browser 
* gh auth status


### Creare release

> Creare la release con in un zip o tar.gz

* gh release create <Tag della release> <File della release>


### Downloadare a release

> Installare gh e loggarsi

* gh release download -R <Url del repository su github> -p *.<Estensione del file di release>