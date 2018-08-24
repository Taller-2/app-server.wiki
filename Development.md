# Guía de desarrollo

## Instalar Python 3.6

Recomendado usar [`pyenv`](https://github.com/pyenv/pyenv).

Mac: Usar Homebrew

Linux:

Instalar dependencias (Debian, Ubuntu):
```
apt-get install -y make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev libffi-dev
```
Instalar pyenv: 

`curl -L https://github.com/pyenv/pyenv-installer/raw/master/bin/pyenv-installer | bash`

Instalar Python 3.6.6
`pyenv install 3.6.6`

Configurar un entorno virtual para el proyecto:
`pyenv virtualenv 3.6.6 taller2`

Crear un archivo `.python-version` en el root del directorio del proyecto con contenidos "`taller2`" para que el entorno se active automáticamente.

## Levantar la aplicación

Instalar dependencias: `pip install -r requirements.txt`

Levantar la aplicación: `sh scripts/run.sh`

## Testing

Flake8 (validador de [PEP8](https://www.python.org/dev/peps/pep-0008/) + extras: `sh scripts/flake8.sh`
Pylint: `sh scripts/pylint.sh`
Tests: `sh scripts/tests.sh`
