# electron-course


## Подготовка среды разработчика

### Устанговка vsCode

```bash
su -
apt-get update
apt-get install eepm
```

Про **eepm** можно почитать [тут!](https://alt-gnome.wiki/epm.html)


```bash
epm play code
```

### Устанговка nvm (Node Version Manager)

```bash
apt-get install nvm
```

Проверим

```bash 
nvm help
```

### Устанговка node js

Для удобства советую посмотреть текущую версию node на сайте [https://nodejs.org/en](https://nodejs.org/en), на текущий момент Latest LTS v22.21.0

```bash
nvm install 22.21.0
```

Посмотрим какие версии установлены у нас

```bash
nvm list
```

В home нужно создать .nvm

Откройте файл ~/.bash_profile и добавьте в самый конец:

```
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"       # Загружает nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # Автодополнение (необязательно)

```

В систему загрузим настройки указаные в файл
```bash 
source ~/.bash_profile 
```

### Установка avn 

Пакет для управления версиями Node.js, который обеспечивает автоматическое переключение версий.

Проест заморожен в 2023 году.

Ссылка на проект [тут!](https://github.com/wbyoung/avn)

```bash
npm install -g avn avn-nvm avn-n
avn setup
```

могут быть ошибки.
Советую переключить версию node js на 12.16.1


Для того, что бы в нашем проекте автоматом переключалась версия nodejs, в нашем проекте создаем файл .nvmrc

```bash
touch .nvmrc
```

в файле .nvmrc прописываем версию которую хотим использовать в проекте в моем случаи это 22.21.0

Теперь если в проекте прописать

```bash
[admin@host-15 simple-app]$ source ~/.bash_profile 
avn could not activate node 22.21.0
```

### Установим yarn

Основной сайт находится [тут!](https://yarnpkg.com/)

```bash
npm i -g yarn
yarn --version
```

## Создаем первый проект simple-app

```bash
yarn init
```










