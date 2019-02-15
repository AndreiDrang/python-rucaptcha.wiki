Чтобы решить GeeTest-капчу через API необходимо:

Найти следующие параметры на странице сайта с капчей (обычно их можно найти внутри функции initGeetest):

1. `gt` - публичный ключ сайта (статический)
1. `challenge` - динамический ключ задания
1. `api_server` - домен API (обязателен для некоторых сайтов)
1. `pageurl` - полный URL страницы с капчей GeeTest

``` python
gee = GeeTest.GeeTest(rucaptcha_key='0aba1234465beaf1935aa83fef9fc0d0', gt='qwerew', api_server='api-na.geetest.com', pageurl='https://www.geetest.com/en/')
result = gee.captcha_handler(challenge=challenge)
```
С contextmanager
``` python
with GeeTest.GeeTest(rucaptcha_key='0aba1234465beaf1935aa83fef9fc0d0', gt='qwerew', api_server='api-na.geetest.com', pageurl='https://www.geetest.com/en/') as gee:
    result = gee.captcha_handler(challenge=challenge)
```