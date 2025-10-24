Ответ на форму:

{<br>
  "args": {<br>

  },<br>
  "data": "",<br>
  "files": {<br>
    "myimg": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAPgIAAA06CAYAAACBVIk+AAAQAElEQVR4AezY227sRBRF0Wj//z+DlCOhiJDQN7urpgcSh9Bx2zWH1wvMx8fHX/5mYAM2YAM2YAM2YAM2YAM2YAM2YAPpDfhvf///wwZswAZswAZswAZswAZswAZswAb6G/COvWMbsAEbsAEbsAEbsAEbsAEbsAEb6G/AO/aObcAGbMAGbMAGb"<br>
  }<br>
   "form": {<br>
    "firstname": "Алексей",<br>
    "group": "РИ-330948",<br>
    "lastname": "Комов",<br>
    "message": "Привет"<br>
  },<br>
  "headers": {<br>
    "Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7",<br>
    "Accept-Encoding": "gzip, deflate",<br>
    "Accept-Language": "ru-RU,ru;q=0.9,en-US;q=0.8,en;q=0.7",<br>
    "Cache-Control": "no-cache",<br>
    "Content-Length": "3159973",<br>
    "Content-Type": "multipart/form-data; boundary=----WebKitFormBoundaryB6hmAU14AATBG0jC",<br>
    "Host": "httpbin.org",<br>
    "Origin": "null",<br>
    "Pragma": "no-cache",<br>
    "Upgrade-Insecure-Requests": "1",<br>
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/141.0.0.0 Safari/537.36",<br>
    "X-Amzn-Trace-Id": "Root=1-68fb72bf-018bd3ba6dbbf4f621ad0bbc"<br>
  },<br>
  "json": null,<br>
  "origin": "80.71.157.221",<br>
  "url": "http://httpbin.org/post"<br>
}<br>

---

args: Параметры запроса через URL отсутствуют, так как форма использует POST.

data: Пусто, потому что все данные отправлены в виде multipart/form-data, а не как raw body.

files: Поле myimg содержит содержимое загруженного файла в формате Base64. Сервер корректно разобрал multipart-запрос.

form: Текстовые поля формы — firstname, lastname, group, message. Все данные пришли корректно.

headers:

Content-Length показывает размер тела запроса (включая файл).

Content-Type указывает на multipart/form-data с границей (boundary) для разделения частей формы.

Другие заголовки (Host, User-Agent, Origin, Cache-Control) передаются браузером и нужны серверу для идентификации и обработки запроса.

origin: IP клиента.

url: URL, на который был отправлен POST-запрос.

json: null, так как данные не отправлялись в формате JSON.

Метод запроса: POST — данные передаются в теле запроса, а не в URL.

Content-Type multipart/form-data: Позволяет отправлять одновременно текстовые поля и файлы. Каждое поле отделено границей (boundary), что позволяет серверу корректно распознавать части.

Ответ сервера: Код состояния 200 OK — запрос обработан успешно. Сервер возвращает JSON с содержимым всех полей формы и файла, а также заголовками.

Принцип работы HTTP:

Клиент формирует POST-запрос с телом, содержащим текстовые и бинарные данные.

Сервер разбирает тело на части (fields + files), сохраняет информацию и формирует JSON-ответ.

Клиент получает подтверждение успешной обработки данных.

---

Практическое задание по курсу WEB-API номер 1 - задание 2

ссылка на задания - https://lectureskpd.readthedocs.io/kpd/_checkpoint.html#dz1-issue3\

Ответы на задания расположены, каждый в своей ветке 

1 - task1

2 - task2 

3 - task3 

4 - task4
