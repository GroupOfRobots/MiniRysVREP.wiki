# Symulator robota mobilnego o zmiennym trybie lokomocji
## Opis projektu
Symulator powstał jako uzupełnienie projektu grupy robotów. Jego celem było stworzenie modelu fizycznego robota mobilnego o zmiennym trybie lokomocji, ze szczególnym naciskiem na dokładne odwzorowanie dynamiki robota. Następnie, tak przygotowany model robota został użyty do przeprowadzenia symulacji współpracy roju robotów.
## Wybór środowiska
Symulator został przygotowany w symulatorze robotów V-REP PRO EDU przy użyciu silnika dynamiki ODE. Aby symulacja przebiegła w oczekiwany sposób, należy ustawić krok symulacji na dt=0.1 ms. Środowisko V-REP można pobrać ze strony http://www.coppeliarobotics.com/.
## Model fizyczny robota
Model fizyczny robota zapisany jest w pliku MiniRys.ttm wraz z kodem w języku Lua stanowiącym najniższą warstwę oprogramowania robota. W takiej formie model jest gotowy do wykorzystania w dowolnej scenie.
## Struktura oprogramowania
Oprogramowanie składa się z dwóch warstw - warstwa najniższa zaimplementowana bezpośrednio w symulatorze w języku Lua, odpowiadająca za dynamikę robota, oraz aplikacja użytkownika zaimplementowana w języku C++, pozwalająca na zadawanie robotowi konkretnych zadań. Warstwy komunikują się ze sobą za pomocą sygnałów: 
* state - sygnał o wartości całkowitej odpowiadający za zmianę trybu poruszania się robota (opisane poniżej)
* linVel - sygnał o wartości zmiennoprzecinkowej oznaczającej prędkość liniową robota [m/s]
* angVel - sygnał o wartości zmiennoprzecinkowej oznaczające prędkość kątową robota [rad/s]
* stop - sygnał o wartości logicznej, wysyłany w celu zatrzymania robota.

### Najniższa warstwa oprogramowania w Lua
Robot może przyjąć jeden z czterech trybów:

1. Tryb balansowania - tryb uruchamiany na początku symulacji - robot utrzymuje pozycję pionową, poprzez zadawanie silnikom odpowiedniej prędkości. Prędkość wyliczana jest za pomocą regulatora kaskadowego opierającego się na regulatorach proporcjonalno-całkująco-różniczkujących: jednego utrzymującego
2. tryb poruszania się z jednym punktem podparcia
3. tryb kładzenia się
4. tryb wstawania
### Api w C++
## Grupa robotów