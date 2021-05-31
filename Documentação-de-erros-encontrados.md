# Durante a execução do tutorial, utilizando o Linux Ubuntu e Mint, o grupo enfrentou alguns problemas, que serão documentados nesta página.

## Extensão do Docker no Visual Studio Code não reconhece o container:
* Caso isso ocorra, basta seguir os passos do tópico "Manage Docker as a non-root user" na seguinte documentação [link](https://docs.docker.com/engine/install/linux-postinstall/)

## Execução do comando ./mvnw

* Primeira execução do ./mvnw

> Durante a execução desse comando pela primeira vez **NÃO** use sudo. Caso contrário criará pastas que não serão acessíveis nos próximos passos do tutorial devido a erros de permissão. E o seguinte erro irá aparecer:
![Screenshot from 2021-05-30 18-28-54](https://user-images.githubusercontent.com/16651018/120120756-cecfee80-c175-11eb-93cf-0761165ea0f7.png)

* Segunda execução, use "sudo ./mvnw". Caso contrário a aplicação não ficará em execução no background.

