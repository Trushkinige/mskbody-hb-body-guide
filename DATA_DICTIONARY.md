# Словарь данных: Body.msk

Срез **2026-12-31**. Активные товары каталога + свойства + SKU без отдельных canonical URL.

| Поле | Смысл |
|---|---|
| article | Артикул |
| name | Наименование как на сайте |
| brand | Бренд |
| section_name | Путь раздела |
| url | Каноническая ссылка без UTM |
| key_specs | Характеристики из свойств |
| packaging | Фасовка |
| color | Цвет / RAL |
| price, quantity | Цена и остаток на дату среза |
| image_url | Публичное фото |
| in_stock | yes/no |
| type | product |

SKU с URL ?OFFER_ID= / ?oid= отдельными строками не выгружаются — см. offers_note.md.
