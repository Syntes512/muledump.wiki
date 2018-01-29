1. Откройте консоль вашего браузера [на странице с игрой](https://www.kabam.com/games/realm-of-the-mad-god/play)
  * Chrome: <kbd>F12</kbd>
  * Firefox: <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>K</kbd>
2. Вставьте этот код в командную строку и нажмите Enter:

  `document.location.href = 'http://' + 'realmofthemadgodhrd.appspot.com/kabam/getcredentials?signedRequest=' + document.getElementsByName("signed_request").item(0).value`

3. Страница откроется с учетными данными; поместите их в свой `accounts.js`, используя` GUID` как свой адрес электронной почты и `Secret` в качестве пароля.