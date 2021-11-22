<br>
<h1 align="center">
  Configurações de ambiente - Linux & Windows 🖥️
</h1>
<br>

## Orientações 📍
* Siga as instruções abaixo para realizar a instalação das dependências necessárias.
* Certifique-se de estar conectado à internet.
* Em caso de impedimentos contate o time de desenvolvimento.

<br>

## Linux 🐧

### Instalação do curl:

`sudo apt-get install curl`


### Instalação do NodeJS na versão 10x (ou superior):

`curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.3/install.sh | bash`

`nvm install v10.21.0`


### Instalação da CLI do Angular:

`sudo npm install -g @angular/cli`


### Instalação do Git:

`sudo apt-get install git`


### Instalação do Java 8:

`sudo add-apt-repository ppa:openjdk-r/ppa`

`sudo apt-get update`

`sudo apt-get install openjdk-8-jdk`

`sudo update-alternatives --config java`


### Instalação do Maven:

`sudo apt install maven`


### Instalação do Docker e Docker Compose:

`sudo apt install docker.io`

`sudo curl -L "https://github.com/docker/compose/releases/download/1.25.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`

`sudo chmod +x /usr/local/bin/docker-compose`

<br>

---

<br>

## Windows 🌐

### Instalação do NodeJS na versão 10x (ou superior):
https://nodejs.org/pt-br/download/


### Instalação da CLI do Angular:
https://angular.io/cli


### Instalação do Git:
https://git-scm.com/downloads


### Instalação e configuração do Java 8:
https://www.youtube.com/watch?v=yWU5bm_pZzY


### Instalação e configuração do Maven:
https://www.youtube.com/watch?v=-ucX5w8Zm8s

### Instalação do Docker e Docker Compose:
https://www.youtube.com/watch?v=sYsIoWtS5LY

* Para rodar a imagem docker do projeto, vá até o arquivo docker/containers/postgres e digite:

`docker-compose up`