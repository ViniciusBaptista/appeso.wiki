## Primeiro deve-se instalar o node.js

#### No debian:

```
curl -sL https://deb.nodesource.com/setup_6.x | bash -
apt-get install nodejs
```
A versão 6.x é a estável no dia de hoje, 20/02/2017

#### No windows:

Baixar na página do [Node.js](https://nodejs.org/en/download/) selecionando a opção do Windows.

Em seguida, executar o arquivo .msi dando o clássico next, next, finish.

## Depois, deve-se instalar o Cordova

É usado o npm

* No Linux e Mac é apenas executar esse comando no terminal.
* No Windows deve-se executar o prompt do node (não testei no prompt sozinho ou sem executar o node).

```
npm install -g cordova
```

## Para desenvolvimento Android
Pode-se seguir a [documentação](http://cordova.apache.org/docs/en/latest/guide/platforms/android/index.html) oficial do Apache Cordova sobre Android


### Máquina virtual java

É preciso ter instalada a jdk e jre pelo menos na versão 8.

#### No Debian:

Deve-se adicionar a source.list o espelho ***backports***. No caso:

```
vim /etc/apt/sources.list.d/
```
* deve-se voltar um diretŕio clicando em: ***../***
* e selecionar o arquivo base da sources.list que tem o mesmo nome
* no vim:


```
deb http://ftp.debian.org/debian/ jessie-backports main
```

* sair do vim

```
apt-get update
apt-get -t jessie-backports install openjdk-8-jre
apt-get -t jessie-backports install openjdk-8-jdk
```
O **-t jessie-backports** é para selecionar o tipo de espelho que se deseja

#### No Windows:

Ir no site da [Oracle](oracle.com/technetwork/java/javase/downloads/index.html) e baixar a versão compatível, tanto do JDK quanto do JRE (acho)

Seguir o clássico next, next, finish

### Baixar e instalar SDK Android

No site do [Android Studio](https://developer.android.com/studio/index.html)

Bem no final da página, na seção: **Get just the command line tools**, escolher o .zip de acordo com o SO.

Baixar o .zip e descompactar

#### No Debian:

Coloquei o diretório descompactado em:

```
~/Documentos/.android-sdk/
```

- Deve-se ir até o diretório tools para executar o **Android SDK Manager**

```
cd ~/Documentos/.android-sdk/tools/
./android
```

#### No Windows 10:

Executar o arquivo android.bat

---
#### Para todos:

Irá abrir uma interface gráfica na qual aparecerão pacotes de ferramentas para instalar, existem quase todas as versões de Android

**NOTA: Se selecionar baixar tudo o que vem de cada versão, irá vir junto ferramentas como Google Glasses e TV, talvez não seja necessário**

**NOTA2: No caso foram instalados 71 pacotes inteiros e ocupou por volta de 100gb.**

Depois de instalados os pacotes, deve-se setar as variáveis de ambiente.

Para isso,

#### no Linux:

* abrir o bashrc

```
vim ~/.bashrc
```
* no vim coloquei antes da frase *If not running interactively, don't do anything*

```
export ANDROID_HOME=~/Documentos/.android-sdk/
export PATH=${PATH}:~/Documentos/.android-sdk/platform-tools:~/Documentos/.android-sdk/tools
```

* fora do vim, para recarregar o arquivo bashrc:

```
source ~/.bashrc
```

#### no Windows:

Na barra de pesquisa digitar: **Environment Variables** (ou varaiáveis de ambiente)

Selecionar a sugestão: **Edit the Environments Variables** (ou editar as variáveis de ambiente)

Na janela, selecionar o botão **Environment Variables**

Irá abrir outra janela, selecionar o **New** (ou novo)

Selecione a variável **PATH** e clique Editar

E altere os valores de acordo com o caminho onde está o **android-sdk**

Como no exemplo:

```
C:\Development\android-sdk\platform-tools
C:\Development\android-sdk\tools
```


---
## PROJETOS

### Criando um projeto ###

Como base para a criação do primeiro projeto existe a [Documentação do Cordova](https://cordova.apache.org/docs/en/latest/guide/cli/index.html)

Para criar um projeto:

```
cordova create nomeProjeto caminho.do.projeto nomeApp
```

* ex:

```
cordova create hello com.example.hello HelloWorld
```

Será criado um diretório com o nome do projeto e a seguinte estrutura:

>***config.xml hooks platforms plugins www***

As alterações dos arquivos devem se ater no diretório **www** que possui arquivos relativos ao desenvolvimento (html, css, javascript) e também o arquivo **config.xml** que determina diretrizes do projeto, como apontar qual é o arquivo inicial


### Adicionando uma plataforma de desenvolvimento###

O cordova gerencia as libs necessárias para buildar de acordo com apenas um arquivo javascript (aquele que voce edita no app), para isso você deve adicionar as plataformas que deseja.

Assim, elas serão inclusas no arquivo **xml** e também no diretório **platform**

Segundo a documentação, **NÃO SE DEVE MEXER NESTE DIRETÓRIO**


```
cordova platform add android --save
```

### Rodando projeto ###

Para criar um apk (build) e testar:

```
cordova run
```

Ele monta o aplicativo e roda no dispositivo real, caso ligado por usb, ou virtual

Para tornar possível seu dispositivo android rodar o teste é preciso ativar a área de desenvolvimento e habilitar o disposito para debug.

No meu caso isto foi feito assim:

>***em configurações -> Sobre o telefone -> clicar 7 vezes sobre o Número de versão -> habilitará a área do Desenvolvedor***

>***em configurações -> Programador -> ativar Depuração USB***

Para criar um dispositivo virtual:

```
android avd
```

Irá abrir uma interface de criação de máquina virtual - Android Virtual Device

É possível criar vários tipos de "celulares" para testar

![Janela do AVD](/home/usuario/Documentos/trocas/esse_semestre/PDM/avd.png)

### Servindo localmente o App ###

```
cordova serve
```
Quando criei um novo html ele não foi capaz de identificar a mudança, será preciso buildar novamente o App, porém, acredito que em mudanças de html e css possam aparecer ser necessitar buildar (fazer teste).
