Configuração do ambiente para MacOS Catalina


01. Android Studio

Instalar o android studio https://developer.android.com/studio/index.html?hl=pt-br e após realizar o download de todos os sdk indicados.







Será necessário também realizar o download do Command line pelo link  https://developer.android.com/studio.







Após fazer o download e remover o zip ele vai ficar com a pasta assim 







Com isso abra o terminal e chegue a pasta do Android/sdk



cd ~

Library/Android/sdk 
mv tools ~Downloads/

`




Ele irá mover a pasta tools de Download para dentro da pasta ~Library/Android/sdk 







Depois de todos os download abaixo é necessário adicionar o android studio as variáveis de ambiente do mac para isso, será necessário editar o arquivo .zshrc 


`

cd ~

sudo nano .zshrc

`

E dentro do arquivo adicionar o seguinte texto: 

 
`

#ANDROID VARIABLE

export ANDROID_HOME=~/Library/Android/sdk
PATH=$PATH:$ANDROID_HOME/build-tools
PATH=$PATH:$ANDROID_HOME/platform-tools
PATH=$PATH:$ANDROID_HOME/tools
PATH=$PATH:$ANDROID_HOME/tools/bin
PATH=$PATH:$ANDROID_HOME/tools/lib

export PATH

`


Ficando desta forma o arquivo. Para salvar o arquivo use o comando control + O. Para confirmar o nome do arquivo que vai ser editado clicar em return e depois clicar em control + X para finalizar o comando. 





02. Realizar download do java

Realizar o download pelo link https://www.java.com/pt_BR/download/mac_download.jsp



Para adicionar o java a variáveis de ambiente é necessário editar o arquivo .zprofile 



cd ~

sudo nano .zprofile


Dentro do arquivo adicionar o texto abaixo: 





#JAVA
export JAVA_HOME=$(/usr/libexec/java_home)
export PATH=$JAVA_HOME/bin:$PATH






Ficando desta forma o arquivo. Para salvar o arquivo use o comando control + O. Para confirmar o nome do arquivo que vai ser editado clicar em return e depois clicar em control + X para finalizar o comando. 









03. Configurar Ruby 



Seguir as etapas do tutorial abaixo.

http://blog.qaninja.io/instalando-ruby-nodejs-e-zsh-no-macos/ 





04. Configurar o Appium

Será necessário instalar o appium por linha de comando, seguindo os comandos abaixo



npm install -g appium
npm install -g appium-doctor 


E após instalar executar o comando para validar que toda a configuração de variáveis de ambiente estão funcionando.



appium-doctor --android


O resultado esperado desta analise seja o seguinte, todas as dependências necessárias para a execução estejam em verde. 



