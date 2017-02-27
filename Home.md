# Symulator robota mobilnego o zmiennym trybie lokomocji
## Opis projektu
Symulator powstał jako uzupełnienie projektu grupy robotów. Jego celem było stworzenie modelu fizycznego robota mobilnego o zmiennym trybie lokomocji, ze szczególnym naciskiem na dokładne odwzorowanie dynamiki robota. Następnie, tak przygotowany model robota został użyty do przeprowadzenia symulacji współpracy roju robotów.
## Wybór środowiska
Symulator został przygotowany w symulatorze robotów V-REP PRO EDU przy użyciu silnika dynamiki ODE. Aby symulacja przebiegła w oczekiwany sposób, należy ustawić krok symulacji na dt=0.1 ms. Środowisko V-REP można pobrać ze strony http://www.coppeliarobotics.com/.
## Model fizyczny robota
Model fizyczny robota zapisany jest w pliku MiniRys.ttm wraz z kodem w języku Lua stanowiącym najniższą warstwę oprogramowania robota. W takiej formie model jest gotowy do wykorzystania w dowolnej scenie.
## Struktura oprogramowania

### Najniższa warstwa oprogramowania w Lua
### Api w C++
## Grupa robotów