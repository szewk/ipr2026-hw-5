# Отчёт по ДЗ 5

Я нарешал на **8**

## 4. Готовый инструмент на localhost

Запуск: `.venv/bin/python server.py --host 127.0.0.1 --port 8000`.


```bash
curl -fsS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -d '{"jsonrpc":"2.0","method":"initialize","id":1,"params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"club-check","version":"1.0"}}}' -w '\n'
curl -fsS -i http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"notifications/initialized"}' -w 'HTTP %{http_code}, bytes %{size_download}\n'
curl -fsS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"tools/list","id":2,"params":{}}' -w '\n'
curl -fsS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"tools/call","id":3,"params":{"name":"ping","arguments":{}}}' -w '\n'
```


```text
{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 12:23:11 GMT
server: uvicorn
content-type: application/json
content-length: 0

HTTP 202, bytes 0
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```


Уведомление без `id` должно получить пустой HTTP 202. Ключ `-i` показывает заголовки этого ответа. У `ping()` нет параметров. В `inputSchema` проверяю, что `properties` пуст и нет обязательных полей в `required`. Поэтому передаю пустой объект `arguments` и ожидаю `pong`.

## 6. Поиск аудитории на localhost

Запуск тестов: `.venv/bin/python -m unittest discover -s tests -v`.

```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.001s

OK
```

При прямых вызовах Python получил для `orbit` ответ `Б-204`, для `ORBIT` — `Клуб не найден`. Через MCP в обоих случаях ожидается `isError: false`.

```bash
curl -fsS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -d '{"jsonrpc":"2.0","method":"initialize","id":1,"params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"club-check","version":"1.0"}}}' -w '\n'
curl -fsS -i http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"notifications/initialized"}' -w 'HTTP %{http_code}, bytes %{size_download}\n'
curl -fsS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"tools/list","id":2,"params":{}}' -w '\n'
curl -fsS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"tools/call","id":3,"params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' -w '\n'
curl -fsS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"tools/call","id":4,"params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}' -w '\n'
```

```text
{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 12:23:12 GMT
server: uvicorn
content-type: application/json
content-length: 0

HTTP 202, bytes 0
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

## 8. Контейнер на ВМ

```bash
docker run -d --name hw5-clubs -p 127.0.0.1:8000:8000 hw5-clubs:local
docker ps
curl -fsS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -d '{"jsonrpc":"2.0","method":"initialize","id":1,"params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"club-check","version":"1.0"}}}' -w '\n'
curl -fsS -i http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"notifications/initialized"}' -w 'HTTP %{http_code}, bytes %{size_download}\n'
curl -fsS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"tools/list","id":2,"params":{}}' -w '\n'
curl -fsS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"tools/call","id":3,"params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' -w '\n'
```

```text
CONTAINER ID   IMAGE             COMMAND                  CREATED          STATUS          PORTS                      NAMES
615476fc5e77   hw5-clubs:local   "python server.py --…"   18 seconds ago   Up 17 seconds   127.0.0.1:8000->8000/tcp   hw5-clubs
{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 13:31:01 GMT
server: uvicorn
content-type: application/json
content-length: 0

HTTP 202, bytes 0
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:
