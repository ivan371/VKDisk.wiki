## Краткое описание
В настройках (application/settings.py) лежат настройки =)

В урлах (application/urls.py) урл для авторизации (social_django.urls)

## Настройка
Идём в наш django.conf. В качестве _**KEY**_ указываем 6385626, в качестве _**SECRET**_ указываем 5ROuIAXIZFxbnJlwIFhl.

url для django template `{% url 'social:begin' 'vk-oauth2' %}`
## Полезные ссылки
1. http://python-social-auth.readthedocs.io/en/latest/
2. https://github.com/python-social-auth/social-docs/blob/master/docs/backends/vk.rst
3. https://vk.com/dev/permissions
4. https://stackoverflow.com/questions/48499606/standalone-applications-should-use-blank-html-as-redirect-uri-to-access-messages