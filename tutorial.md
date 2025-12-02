## 008 Создание структуры проекта с помощью bozon

Установим bozon https://github.com/railsware/bozon

```bash
 yarn global add bozon

 bozon -V
 bozon --help
```

Создадим приложение
```bash
bozon new electron
```

```bash
cd electron
bozon start

bozon test

bozon start --reload
```