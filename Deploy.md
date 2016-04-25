## Software para deploy

O deploy deste projeto é automatizado utilizando-se o software Gulp, módulo de automatização sobre node.js.

É necessário configuar um arquivo chamado `build.properties` no mesmo diretório onde o arquivo `gulp.js` está criado.

### Módulos necessários

Alguns módulos node.js são necessários serem instalados:

* **gulp-bump**: Módulo para gravar alterações em arquivos de configuração

    npm install gulp-bump --save

* **gulp-util**: Módulo para saídas de log no console

    npm install gulp-util --save

* **yargs**: Módulo para tratar argumentos passados por linha de comando:

    npm install yargs --save

* **gulp-if**: Testes condicionais

    npm install gulp-if --save

* **ini**: Ler arquivos de configuração

    npm install ini --save

* **gulp-git**: Módulo para interagir com comandos git

    npm install gulp-git --save

* **gulp-ssh**: Módulo para iteração usando ssh

    npm install gulp-ssh --save

* **rsyncwrapper**: Módulo para sincronização rsync sobre ssh

    npm install rsyncwrapper --save