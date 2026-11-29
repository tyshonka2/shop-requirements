- FR-01: WHEN клієнт бронює товар у кількості, що не перевищує залишок на точці `STOCK.quantity`, система SHALL створити бронь зі статусом `accepted`.

- FR-02: WHEN бронь створено, система SHALL зменшити залишок товару `STOCK.quantity` на `RESERVATION_ITEM.quantity`

- FR-03: WHEN бронь створено, система SHALL зафіксувати `RESERVATION_ITEM.unit_price` = `PRODUCT.price` на момент броні

- FR-04: WHEN бронь створено, система SHALL встановити строк броні на `RESERVATION.expires_at` = `RESERVATION.created_at` + 5 діб

- FR-05: IF клієнт бронює товар, який відсутній на точці видачі `STOCK.quantity` = 0, THEN система SHALL відхилити бронь і показати повідомлення "Товар відсутній на точці видачі"

- FR-06: IF бронь відхилено, THEN система SHALL не змінювати залишок товару `STOCK.quantity`

- FR-07: IF клієнт бронює товар в більшій кількості, ніж є на точці видачі `RESERVATION_ITEM.quantity` > `STOCK.quantity` > 0, THEN система SHALL відхилити бронь і показати повідомлення "Товар в даній кількості не доступний на обраній точці видачі"

- FR-08: IF бронь відхилено, THEN система SHALL не створювати `RESERVATION` та `RESERVATION_ITEM`

- FR-09: IF клієнт не увійшов в систему, THEN система SHALL не дозволити бронювання та запропонувати вхід(UC-01)

- FR-10: WHEN бронь створено, система SHALL прив'язати бронь до клієнта `CUSTOMER`, який її створив, та до точки видачі `PICKUP_POINT`

- FR-11: WHEN бронь створено, система SHALL створити позицію броні
  (`RESERVATION_ITEM`) із заброньованою кількістю (`quantity`).
