## Subir aplicação 


1. Abrir o Genymotion e esperar carregar o device 


2. Com o promt aberto e com permissão de administrar, rodar o comando abaixo para verificar o id do device emulado 

 `
 adb devices
 ` 

necessário para utilizar no arquivo `appium.tx`.


3. Dentro do projeto existe a pasta apk que contém o  apk para ser realizado o teste.


4. No arquivo appium.txt, possui todas as caps necessárias para subir a aplicação 


5. Com o comando abaixo pelo cmd a aplicação irá subir

`
appium
`
 
6. Pelo cmd dentro da pasta que está o arquivo `appium.tx` e o apk,inserir o comando 

`
Arc
`


## Rodar Cenarios


1. Para rodar um cenário especifico, é só adicionar a @tag do projeto 

`
cucumber -t @tag 
`

2. Para rodar todos os cenários 

`
cucumber
`

3. Report no formato do Cucumber Report 

`
cucumber -t @tag --format html --out log/cenarioName.html
`



### Se voce tiver alguns dos problemas abaixo eu resolvi seguindo o tutorial dos links abaixo: 

- Seguir a parte 1 deste link 

https://medium.com/2359media/tutorial-automated-testing-on-android-and-ios-with-appium-testng-and-java-on-mac-210119edf323

https://stackoverflow.com/questions/29108172/xcrun-unable-to-find-simctl

