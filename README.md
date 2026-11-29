# Сайт «Мой Круг»

Статичный лендинг для GitHub Pages и для ссылок RuStore (описание, политика конфиденциальности, оферта, возврат, согласие, контакты).

Ожидаемый адрес (как у CRM Риелтор):

`https://vitaliyskorickiy.github.io/moy-krug-site/`

Репозиторий `VitaliySkorickiy/moy-krug-site` **ещё не создавался и не публиковался**. Ничего не пушить и не включать Pages, пока Виталий не даст отдельную команду.

Образец: `https://vitaliyskorickiy.github.io/crm-rieltor-site/` (хостинг — GitHub Pages того же аккаунта).

## Состав

- `index.html` — описание, 10 преимуществ, цена 490 ₽, скачивание, документы, контакты
- `privacy.html` — политика конфиденциальности
- `offer.html` — публичная оферта
- `refund.html` — политика возврата
- `consent.html` — согласие на обработку персональных данных
- `style.css`, `icon.png`, `.nojekyll`
- `screenshots/` — кадры самого приложения (вымышленные имена Марина, Елена, Ольга)

Иконка сайта взята из `/workspace/app-icons/moykrug.png`. Иконку приложения это не меняет.

Кнопка «Скачать APK» ведёт на:

`https://github.com/VitaliySkorickiy/moy-krug-site/releases/latest/download/moy-krug.apk`

Пока релиза нет, ссылка отдаёт 404. После сборки достаточно загрузить файл `moy-krug.apk` в GitHub Release — URL на сайте менять не нужно.

Канал: https://t.me/moykrug_app  
Бот: https://t.me/moykrug_app_bot

## Как опубликовать одной командой (только после команды Виталия)

Из корня комплекта, на машине с доступом к GitHub аккаунта VitaliySkorickiy:

```bash
# 1. Создать публичный репозиторий (один раз).
gh repo create VitaliySkorickiy/moy-krug-site --public --description "Сайт приложения Мой Круг для RuStore" --source /dev/null

# 2. Залить содержимое этой папки в корень репозитория и включить Pages.
cd /workspace/moykrug-sales/site
git init
git add .
git commit -m "Сайт Мой Круг для RuStore"
git branch -M main
git remote add origin https://github.com/VitaliySkorickiy/moy-krug-site.git
git push -u origin main
gh api -X PUT repos/VitaliySkorickiy/moy-krug-site/pages -f "source[branch]=main" -f "source[path]=/"
```

Или вручную: создать публичный репозиторий `moy-krug-site`, загрузить в его корень файлы этой папки, в Settings → Pages выбрать branch `main`, folder `/` (root). Через 1–2 минуты сайт откроется по адресу выше. Проверить в режиме инкогнито, что страницы открываются без входа.

После сборки APK:

```bash
gh release create v1.0.6 /путь/к/moy-krug.apk --repo VitaliySkorickiy/moy-krug-site --title "Мой Круг 1.0.6" --notes "Первая публикационная сборка"
```

Файл в релизе должен называться ровно `moy-krug.apk`.

Исходники приложения и секреты в этот репозиторий не класть — только этот сайт.
