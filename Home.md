# Найденные решения

### Уменьшенное изображение на мобилках
`<meta name="viewport" content="width=device-width, initial-scale=1">`
[Хабр](https://qna.habr.com/q/44448)

### Обновление страницы каждые X секунд
`<meta http-equiv="refresh" content="5>`
[Стак](https://stackoverflow.com/questions/2787679/how-to-reload-page-every-5-seconds)

### Ширина картинки не увеличилась после width: 200%
`flex-shrink: 0;`
[Моя ишшу](https://github.com/verymoko/verymoko.github.io/issues/1)

### Крутилка дива за курсором
[Стак](https://stackoverflow.com/questions/37261051/rotate-div-to-mouse-position/37261284)
`const angle = Math.atan2(clientY - arrowCenter.y, clientX - arrowCenter.x);`
↓
`const angle = Math.atan2(clientY - arrowCenter.y, clientX - arrowCenter.x) - Math.PI;`