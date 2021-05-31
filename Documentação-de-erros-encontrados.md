# Durante a execução do tutorial, utilizando o Linux Ubuntu e Mint, o grupo enfrentou alguns problemas, que serão documentados nesta página.

## Extensão do Docker no Visual Studio Code não reconhece o container:
> Caso isso ocorra, basta seguir os passos do tópico "Manage Docker as a non-root user" na seguinte documentação [link](https://docs.docker.com/engine/install/linux-postinstall/)

## Configuração do JAVA_HOME
> Primeiramente tenha certeza de que uma versão recente do JAVA esteja devidamente instalada (Utilizamos a versão: **java-11-openjdk-amd64**)**
> Depois de instalar a versão atualizada, configure o path:
> 1. Para editar abra o seguinte diretório: **sudo vi /etc/environment**
> 1. Adicione o path a seguir e salve o arquivo: **JAVA_HOME="/usr/lib/jvm/java-11-openjdk-amd64/"**
> 1. Para a mudança ter efeito, execute o comando: **source /etc/environment**
> 1. Verifique se a variável está configurada e o caminho está sendo retornado com sucesso: **echo $JAVA_HOME**


## Execução do comando ./mvnw

> **Primeira execução do ./mvnw**

> Durante a execução desse comando pela primeira vez **NÃO** use sudo. Caso contrário criará pastas que não serão acessíveis nos próximos passos do tutorial devido a erros de permissão. E o seguinte erro irá aparecer:
![Screenshot from 2021-05-30 18-28-54](https://user-images.githubusercontent.com/16651018/120120756-cecfee80-c175-11eb-93cf-0761165ea0f7.png)


