# Setup
Video walk-through: https://youtu.be/4Kgu8OnjrJw
1. Download or Open PyCharm by JetBrains
2. Select new project from Git or click the Git dropdown and select clone
3. On the Voting Booth github page select the green code button and copy the link
4. Paste the link in the URL section on PyCharm
5. Once everything is finished go to File->Settings->Project:ask-meagain->Python Interpreter
6. Add the following packages/libraries to the project:
* Cython
* Django <-- download first (v3.1.8)
* PyJWT
* asgiref
* certifi
* cffi
* chardet
* charset-normalizer
* cryptography
* defusedxml
* django-social-auth
* httplib2
* idna
* oauth2
* oauthlib
* pip
* pycparser
* pyparsing
* python-openid
* python3-openid
* pytz
* pyusb
* requests
* requests-oauthlib
* setuptools
* six
* social-auth-app-django <-- download second
* social-auth-core
* sqlparse
* urlib3
7. Switch to the develop branch in the bottom right corner of PyCharm (if applicable)
8. In the terminal window type "python manage.py runserver 8000"
9. Click the link that appears in the terminal window

# Other Notes
* https://www.djangoproject.com/ is your best start place for learning how to do something in Django
* Running makemigrations (see database_doc.md) should be tried early on when troubleshooting an unexpected issue