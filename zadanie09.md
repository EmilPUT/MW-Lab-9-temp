PS C:\Users\Student_PL\Desktop\mw-lab-9-temp\breach-checker> docker compose exec prometheus wget -qO- http://log:5001/metrics
...
# HELP log_attempts_total Liczba zarejestrowanych prób sprawdzenia
# TYPE log_attempts_total counter
log_attempts_total{found="false"} 28.0
log_attempts_total{found="true"} 5.0
...

Dlaczego etykietą jest tylko found, a nie hash_prefix:
Ze względów prywatności (nie chcemy śledzić ani ujawniać fragmentów haseł/hashy w metrykch) oraz technicznych – aby nie doprowadzić do eksplozji liczby szeregów czasowych (tzw. wysokiej kardynalności) w Prometheusie.

Co dzieje się z licznikiem po docker compose up -d --build log i dlaczego:
Licznik zostaje zresetowany, ponieważ jest trzymany w pamięci operacyjnej (RAM) działającego procesu aplikacji, a przebudowa i restart kontenera powodują uruchomienie nowej instancji usługi od czystej karty.



3.

PS C:\Users\Student_PL\Desktop\mw-lab-9-temp\breach-checker> # Windows PowerShell
>> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -w " czas: %{time_total}s\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{
  "found": false
}
 czas: 0.022218s

PS C:\Users\Student_PL\Desktop\mw-lab-9-temp\breach-checker> docker compose exec db psql -U breach -d breachdb -c "INSERT INTO leaked_hashes VALUES ('bc45408273d7e1914b741c3407b0b559764f7876');"
INSERT 0 1

PS C:\Users\Student_PL\Desktop\mw-lab-9-temp\breach-checker> # Windows PowerShell
>> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -w " czas: %{time_total}s\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{
  "found": false
}
 czas: 0.009622s

PS C:\Users\Student_PL\Desktop\mw-lab-9-temp\breach-checker> docker compose exec redis redis-cli keys *
>> docker compose exec redis redis-cli ttl bc45408273d7e1914b741c3407b0b559764f7876
1) "bc45408273d7e1914b741c3407b0b559764f7876"
(integer) 193

PS C:\Users\Student_PL\Desktop\mw-lab-9-temp\breach-checker> docker compose exec redis redis-cli del bc45408273d7e1914b741c3407b0b559764f7876
(integer) 1

PS C:\Users\Student_PL\Desktop\mw-lab-9-temp\breach-checker> # Windows PowerShell
>> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -w " czas: %{time_total}s\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{
  "found": true
}
 czas: 0.028127s

PS C:\Users\Student_PL\Desktop\mw-lab-9-temp\breach-checker> docker compose stop redis
[+] stop 1/1
 ✔ Container breach-checker-redis-1 Stopped                                                                         0.3s

PS C:\Users\Student_PL\Desktop\mw-lab-9-temp\breach-checker> # Windows PowerShell
>> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -w " czas: %{time_total}s\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{
  "found": true
}
 czas: 3.343820s

PS C:\Users\Student_PL\Desktop\mw-lab-9-temp\breach-checker> docker compose logs --tail=20 backend
backend-1  | check: hash=bc454... cache=hit
backend-1  | 172.18.0.6 - - [18/Dec/2026 10:42:38] "POST /check HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:42:38] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:42:44] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:42:49] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:42:54] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:42:59] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:43:04] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=bc454... cache=miss
backend-1  | 172.18.0.6 - - [18/Dec/2026 10:43:09] "POST /check HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:43:09] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:43:15] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:43:20] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:43:25] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:43:30] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=bc454... cache=niedostępny
backend-1  | 172.18.0.6 - - [18/Dec/2026 10:43:31] "POST /check HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:43:35] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:43:40] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [18/Dec/2026 10:43:46] "GET /health HTTP/1.1" 200 -

PS C:\Users\Student_PL\Desktop\mw-lab-9-temp\breach-checker> docker compose start redis
[+] start 1/1
 ✔ Container breach-checker-redis-1 Started                                                                         0.2s

Dlaczego backend odpowiadał false mimo obecności hasła w bazie 
brak inwalidzacji cache przy zapisie / buforowanie negatywne.

Dwa sposoby na naprawę
np. czyszczenie/inwalidzacja klucza w Redis podczas operacji INSERT lub ustawianie krótkiego TTL dla negatywnych wyników.

Co stałoby się przy zatrzymanym Redisie bez bloku except redis.RedisError
aplikacja zwróciłaby błąd 500 zamiast wykonać zapytanie bezpośrednio do bazy danych PostgreSQL – mechanizm awaryjnego pomijania cache / fallback