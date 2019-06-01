1. Crear una cuenta en [Heroku](https://www.heroku.com)
2. Descargar e instalar [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli)
    * Ubuntu (+16):
        `$ sudo snap install --classic heroku`
    * MacOS:
        * Opción 1: Descargar el [instalador](https://cli-assets.heroku.com/heroku.pkg)
        * Opción 2:
            `$ brew tap heroku/brew && brew install heroku`
    * Windows:
        * [Instalador x64](https://cli-assets.heroku.com/heroku-x64.exe)
        * [Instalador x86](https://cli-assets.heroku.com/heroku-x64.exe)
3. Una vez instalado, abrir un terminal e ingresar:
    `$ heroku login -i`

Luego de ingresar nuestros datos de login para Heroku, quedamos logueados en forma permanente y ya podemos utilizar los comandos de la Heroku CLI.
