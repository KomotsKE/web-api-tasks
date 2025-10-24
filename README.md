Задание 2 

Подключение к сайту - example.com 

команда для подключения - telnet example.com 80

запрос:

GET / HTTP/1.1 <br>
Host: example.com <br>
User-Agent: Mozilla/5.0 <br>
Accept: text/html <br>
Connection: close <br>

Ответ: 
HTTP/1.1 200 OK <br>
Content-Type: text/html<br>
ETag: "bc2473a18e003bdb249eba5ce893033f:1760028122.592274"<br>
Last-Modified: Thu, 09 Oct 2025 16:42:02 GMT<br>
Cache-Control: max-age=86000<br>
Date: Fri, 24 Oct 2025 09:42:44 GMT<br>
Content-Length: 513<br>
Connection: close<br>
X-N: S<br>

<!doctype html><html lang="en"><head><title>Example Domain</title><meta name="viewport" content="width=device-width, initial-scale=1"><style>body{background:#eee;width:60vw;margin:15vh auto;font-family:system-ui,sans-serif}h1{font-size:1.5em}div{opacity:0.8}a:link,a:visited{color:#348}</style><body><div><h1>Example Domain</h1><p>This domain is for use in documentation examples without needing permission. Avoid use in operations.<p><a href="https://iana.org/domains/example">Learn more</a></div></body></html>


Анализ и описание работы 

Первая строка ответа (HTTP/1.1 200 OK) содержит: версию протокола, код состояния (200 — успешная обработка), текстовое описание (“OK”).

Далее идут заголовки: Content-Type — формат передаваемого контента (HTML); Content-Length — длина тела ответа в байтах;
Date — дата формирования ответа; Connection — политика соединения. Закрытие соединения. После передачи всего контента сервер закрывает TCP-соединение.

Тело ответа.После пустой строки идёт HTML-код страницы, который клиент (например, браузер) затем визуализирует.

HTTP-протокол работает по принципу запрос-ответ поверх TCP. Клиент формирует запрос с методом и заголовками, сервер возвращает код состояния, заголовки и содержимое. В данном случае обмен завершился успешно, код 200 подтверждает корректную обработку запроса и передачу HTML-страницы.

Практическое задание по курсу WEB-API номер 1 - задание 2

ссылка на задания - https://lectureskpd.readthedocs.io/kpd/_checkpoint.html#dz1-issue3\

Ответы на задания расположены, каждый в своей ветке 

1 - task1

2 - task2 

3 - task3 

4 - task4
