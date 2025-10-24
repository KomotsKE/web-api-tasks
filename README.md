Задание 3 

Подключение: 
telnet httpbin.org 80 

---

Запрос: <br>
GET /ip HTTP/1.1<br>
Host: httpbin.org<br>
Accept: */*<br>

Ответ:

HTTP/1.1 200 OK<br>
Date: Fri, 24 Oct 2025 11:47:33 GMT<br>
Content-Type: application/json<br>
Content-Length: 32<br>
Connection: keep-alive<br>
Server: gunicorn/19.9.0<br>
Access-Control-Allow-Origin: *<br>
Access-Control-Allow-Credentials: true<br>

{<br>
   "origin": "80.71.157.221"<br>
}<br>

Код 200 OK — запрос выполнен успешно.

Сервер возвращает JSON с IP клиента (origin)

HTTP работает по схеме: клиент → сервер → клиент; запрос содержит метод, путь, заголовки; сервер отвечает статусом, заголовками и телом.

---

Запрос:
GET /get?foo=bar&1=2&2/0&error=True HTTP/1.1<br>
Host: httpbin.org<br>
Accept: */*<br>

Ответ:

HTTP/1.1 200 OK<br>
   "args": {<br>
        "1": "2",<br>
        "2/0": "",<br>
        "error": "True",<br>
        "foo": "bar"<br>
        },<br>
        "headers": {<br>
        "Accept": "*/*",<br>
        "Host": "httpbin.org",<br>
        "X-Amzn-Trace-Id": "Root=1-68fb67c0-4b1b219e2dd124f7772e8f60"<br>
        },<br>
        "origin": "80.71.157.221",<br>
        "url": "http://httpbin.org/get?foo=bar&1=2&2%2F0&error=True"<br>
        }<br>

Код 200 OK — запрос выполнен успешно.

Сервер возвращает JSON с:

args — параметры строки запроса (foo=bar, 1=2, 2/0=, error=True).

headers — заголовки запроса.

origin и url — IP клиента и полный URL запроса.

HTTP передаёт данные через строку запроса для GET. Сервер парсит параметры и возвращает их в JSON. Клиент получает подтверждение корректного запроса.

---

Запрос:
POST /post HTTP/1.1<br>
Host: httpbin.org<br>
Accept: */*<br>
Content-Length: 29<br>
Content-Type: application/x-www-form-urlencoded<br>

foo=bar&1=2&2%2F0=&error=True<br>

Ответ:

HTTP/1.1 200 OK<br>
   "args": {<br>
        "1": "2",<br>
        "2/0": "",<br>
        "error": "True",<br>
        "foo": "bar"<br>
        },<br>
        "headers": {<br>
        "Accept": "*/*",<br>
        "Content-Length": "29",<br>
            "Content-Type": "application/x-www-form-urlencoded",<br>
        "Host": "httpbin.org",<br>
        "X-Amzn-Trace-Id": "Root=1-68fb68d3-2602dec0628cc21538f195ee"<br>
        },<br>
        "json": null,<br>
        "origin": "80.71.157.221",<br>
        "url": "http://httpbin.org/post"<br>
        }

Код 200 OK — запрос выполнен успешно.

JSON показывает form данные, заголовки, origin, url.

Сервер видит тело POST-запроса и корректно его обрабатывает.

POST передаёт данные в теле запроса.

Content-Length обязателен для указания размера тела.

Если Content-Length неверный — сервер вернёт 400 Bad Request.

---

Запрос:<br>
GET /cookies/set?country=Ru HTTP/1.1<br>
Host: httpbin.org<br>
Accept: */*<br>

Ответ:

HTTP/1.1 302 FOUND<br>
Date: Fri, 24 Oct 2025 11:57:29 GMT<br>
Content-Type: text/html; charset=utf-8<br>
Content-Length: 223<br>
Connection: keep-alive<br>
Server: gunicorn/19.9.0<br>
Location: /cookies<br>
Set-Cookie: country=Ru; Path=/<br>
Access-Control-Allow-Origin: *<br>
Access-Control-Allow-Credentials: true<br>

<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 3.2 Final//EN"><br>
<title>Redirecting...</title><br>
<h1>Redirecting...</h1><br>
<p>You should be redirected automatically to target URL: <a href="/cookies">/cookies</a>.  If not click the link.<br>

---

Запрос:
GET /cookies HTTP/1.1<br>
Host: httpbin.org<br>
Accept: */*<br>

Ответ:

HTTP/1.1 200 OK<br>
Date: Fri, 24 Oct 2025 12:04:24 GMT<br>
Content-Type: application/json<br>
Content-Length: 20<br>
Connection: keep-alive<br>
Server: gunicorn/19.9.0<br>
Access-Control-Allow-Origin: *<br>
Access-Control-Allow-Credentials: true<br>

{<br>
    "cookies": {}<br>
}<br>

---

Запрос:<br>
GET /redirect/4 HTTP/1.1<br>
Host: httpbin.org<br>
Accept: */*<br>

Ответ:

HTTP/1.1 302 FOUND<br>
Date: Fri, 24 Oct 2025 12:00:29 GMT<br>
Content-Type: text/html; charset=utf-8<br>
Content-Length: 247<br>
Connection: keep-alive<br>
Server: gunicorn/19.9.0<br>
Location: /relative-redirect/3<br>
Access-Control-Allow-Origin: *<br>
Access-Control-Allow-Credentials: true<br>

<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 3.2 Final//EN"><br>
<title>Redirecting...</title><br>
<h1>Redirecting...</h1><br>
<p>You should be redirected automatically to target URL: <a href="/relative-redirect/3">/relative-redirect/3</a>.  If not click the link.<br>

Код 302 FOUND. редирект на /relative-redirect/3

Заголовок Location: /relative-redirect/3 указывает на новый URL.

Тело содержит HTML с ссылкой для редиректа.

---

Практическое задание по курсу WEB-API номер 1 - задание 2

ссылка на задания - https://lectureskpd.readthedocs.io/kpd/_checkpoint.html#dz1-issue3\

Ответы на задания расположены, каждый в своей ветке 

1 - task1

2 - task2 

3 - task3 

4 - task4
