1. Откройте консоль браузера [на странице с игрой](http://www.kongregate.com/games/wild_shadow/realm-of-the-mad-god)
  * Chrome: <kbd>F12</kbd>
  * Firefox: <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>K</kbd>
2. Вставьте код в командную строку и нажмите Enter:

  `document.location.href = 'http://' + 'realmofthemadgodhrd.appspot.com/kongregate/getcredentials?' + jQuery.param({ userId: active_user.id(), gameAuthToken: active_user.gameAuthToken()})`

3. Страница откроется с учетными данными; поместите их в свой `accounts.js`, используя` GUID` как свой адрес электронной почты и `Secret` в качестве пароля.
