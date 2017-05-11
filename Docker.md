# USANDO DOCKER COM CORDOVA

## O QUE É DOCKER? ONDE POSSO APRENDER?

Seguem links com dicas de onde aprender a mexer com Docker:
- Tem o livro do Rafael Gomes, [Docker para desenvolvedores](https://github.com/gomex/docker-para-desenvolvedores)
- E o canal dele no [youtube](https://www.youtube.com/watch?v=0ZYQoWDe4uc)
- Existe o canal [Linux Tips](https://www.youtube.com/watch?v=0cDj7citEjE&list=PLf-O3X2-mxDk1MnJsejJwqcrDC5kDtXEb)

## Primeiro é necessário instalar o docker

> Segui as seguintes instruções do site [Docker](https://store.docker.com/search?offering=community&type=edition):
> Para o Windows o DOcker apenas roda nas versões Microsoft Windows 10 Professional ou Enterprise 64-bit. Para todos os outros, baixar o [Docker ToolBox](https://www.docker.com/products/docker-toolbox)

### No Ubuntu (a versão testada 16.04):

```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

sudo add-apt-repository \ "deb [arch=amd64] https://download.docker.com/linux/ubuntu \ $(lsb_release -cs) \ stable"

sudo apt-get update

sudo apt-get install docker-ce
```

### No Windows 10

>OBS: Não existe versão para arquitetura 32 bits

Para este tutorial usarei a versão Docker Toolbox. Seguindo este passo a passo da própria [documentação](https://docs.docker.com/toolbox/toolbox_install_windows/#step-1-check-your-version)

---
### Para todos:

E para testar se tudo correu bem:

```
sudo docker run hello-world
```

## Depois é necessário baixar uma imagem docker ##

Foi escolhida uma imagem no Docker Hub que já continha o cordova.

Esta imagem pode ser vista [aqui](https://store.docker.com/community/images/beevelop/cordova)

Para baixá-la, usei o código:

```
docker pull beevelop/cordova:latest
```

> **OBS: A IMAGEM FICOU COM 38 GIGAS **

## Fazendo run da imgem ##

>**IMPORTANTE!** É necessário já possuir o repositório appeso obtido no GitHub

Após alguns testes cheguei no seguinte run:

```
sudo docker run --name cordova --privileged -v /dev/bus/usb:/dev/bus/usb -d -v [CAMINHO DE ONDE ESTA A PASTA appeso]/appeso:/opt/appeso -t beevelop/cordova
```
- `--name cordova`: é o nome do container
- `--privileged`: é o que dá permissão para executar e acessar as portas usb
- `-v /dev/bus/usb:/dev/bus/usb`: monta a "porta usb" ouvindo a do host
- `-d`: é para deamonizar o docker, segui isso de um outro docker feito por um colega, mas não sei qual é a real função dele aqui
- `-v ~/appeso:/opt/appeso`: monta o volume hello ouvindo o diretorio helo
- `-t`: faz a run em modo terminal (não sei se é realmente necessario, poderia ser -d)

## Executando o container ##

Note que após fazer o **run** o container já está rodando

```
sudo docker ps
```
Para executar:
```
sudo docker exec -it cordova bash
```

## Fazendo build e outras notas ##

Para fazer build deve-se ir até o diretório montado. Nocaso, /opt/trenstatus-cordova/

```
cd /opt/trenstatus-cordova
```
Ao chegar no diretório, pode-se realizar os comandos normais do cordova:

```
cordova run
cordova platform add android
```

### Fazendo build a primeira vez ###

Como o projeto está apenas com a source modificada (www) o resto do projeto está apenas inicializado
Deve-se adicionar uma plataforma ao projeto, no caso, Android.

```
cordova platform add android
```

> **NOTA: NESTE COMANDO ACREDITO NÃO SER BOM USAR O --SAVE, POIS ELE ADICIONA AO PROJETO (ARQUIVO .XML) AS CONFIGURAÇÕES ANDROID**

### Notas ###

O container docker deve ser apenas para rodar os comandos cordova, todas as modificações devem ser feitas no host
