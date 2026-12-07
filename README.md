## Проверка API

Запустите backend и отдельную тестовую базу, затем в отдельной папке выполните:

```bash
git clone https://git.sourcecraft.dev/practicum/tests-web-larek-express.git
cd tests-web-larek-express
BASE_URL=http://localhost/api/ bash api/run.sh --project=admin
```

Если ваш PR из `review` направлен в `main`, задайте в своём репозитории переменную GitHub Actions `WEBLAREK_MODE` со значением `admin`. Для PR в `admin` режим выбирается по целевой ветке. Проверки создают данные и должны запускаться на отдельной тестовой базе.
