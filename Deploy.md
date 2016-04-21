## Software para deploy

O deploy deste projeto é automatizado utilizando-se o software [Phing](https://www.phing.info/) - https://www.phing.info/.

Basicamente este software se utiliza de um arquivo em formato xml, chamado build.xml, para executar uma série de tarefas, desde entrada de dados em linha de comando, até transferência de arquivos por FTP ou execução de comandos GIT.

### Instalando o Phing

A maneira mais fácil e rápida é baixar o arquivo phing-lastest.phar no diretório raiz do próprio projeto. Neste projeto, nesta etapa, mantemos versionada a última versão compatível com o arquivo build.xml, com o nome phing.phar.

Download direto [phing-latest.phar](http://www.phing.info/get/phing-latest.phar)

É necessário instalar também o plugin para GIT

    pear install VersionControl_Git

