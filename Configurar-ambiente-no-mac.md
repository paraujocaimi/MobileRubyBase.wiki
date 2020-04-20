
## Configurar Java no mac

#### **Realizar download do java** 

Realizar o download pelo link https://www.java.com/pt_BR/download/mac_download.jsp 

#### **Criar arquivo .bash_profile** 

O arquivo .bash_profile irá conter toda as várias de ambiente, o comando abaixo fará com que seja criado as váriaveis de ambiente para o java, e poder assim realizar os testes. 


`cd ~`

`sudo nano .bash_profile`

`source ~/.bash_profile`


Qualquer duvida está é a url de referencia: https://engenhariade.software/questions/50980/como-criar-bash-profile-e-profile 


Dentro do arquvo .bash_profile inserir este comando no final do arquivo.


`export JAVA_HOME=$(/usr/libexec/java_home -v 1.8)`

`export ANDROID_HOME=~/Library/Android/sdk`

`PATH=$PATH:$ANDROID_HOME/platform-tools`

`PATH=$PATH:$ANDROID_HOME/tools`

`PATH=$PATH:$ANDROID_HOME/tools/bin`

`PATH=$PATH:$ANDROID_HOME/tools/lib`

`PATH=$PATH:$JAVA_HOME/bin`

`export PATH`


## Configurar Ruby no mac 

Seguir as etapas do tutorial abaixo. 

http://blog.qaninja.io/instalando-ruby-nodejs-e-zsh-no-macos/ 

## Configurar Appium

Na raiz do computador instalar o appium e appium-doctor como admin
`
npm install -g appium
`
`
npm install -g appium-doctor 
``

Dentro da pasta do projeto, onde fica o Gemfile inserir o comando 

`
bundler install
`

assim irá instalar todas as dependencias vinculadas ao arquivo Gemfile. 


Será necessário remover um dependencia e instalar ela de forma correta, para isso remover o pacote eventmachine para instalar corretamente

`
gem uninstall eventmachine
`

para instalar pacote corretamente

`
gem install eventmachine --platform ruby
`

Após realizar a instalação de todos as dependencias necessárias rodar o

`
appium-doctor --android
``

para verificar se não está faltando nada no computador.


## Configurando emulador 

Para gerar o emulador Android, temos duas opções utilizar o emulador do próprio android studio, ou utilizar o Genymotion.

Logo abaixo terá um mini tutorial de como configurar o Genymotion 

**Genymotion**

- Instalar Virtual Box, indico buscar uma versão mais estável sempre. Quando terminar a instalção reiniciar o computador. 
https://www.virtualbox.org/wiki/Downloads 

- Instalar o Genymotion
https://www.genymotion.com/download/ 


