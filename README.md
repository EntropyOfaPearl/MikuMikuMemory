STRONA HOSTOWANA NA ADRESIE:
https://entropyofapearl.github.io/MikuMikuMemory/


UWAGI:
!!przetwarzanie platnosci troche zajmuje i może ale nie musi wywalać błędu bo tak (dodane dla realizmu)!!
!!trzeba zezwolić na autoodtwarzanie!!!!
!!sklepy do mikrotranzakcji maja specyficzny hitbox!!
<img width="590" height="422" alt="HITBOXY" src="https://github.com/user-attachments/assets/cf0c2278-5627-4680-b120-c3c633a75dbb" />


Zmiany od założeń projektu:
poziomy trudności zamiast w selectcie są w png bo ładniej wyglądają 😊😊, mają też inne nazwy bo śmieszne
dodanie ekranu startowego, uzasadnienie: fajnie wygląda.
zmiana systemu punktacji z liczby ruchów, na punkty + bonusCzasowy + bonusRuchow
punkty są liczone po parze odkrytej
zmiana czasu z liczonego od zera, na odliczany od psuedolosowego od 3 do 6 minut, uzasadnienie: większa presja
dodanie mikrotranzakcji : $$$$
system żyć regenerujący się po czasie: ograniczenie darmowej gry użytkonika, więcej pieniędzy z mikrotranzakcji $$$$$
formularz z walidacją danych karty kredytowej : czymś trzeba za mikrotranzakcje zapłacić
dodanie panelu bocznego: wyświetla czas, punkty, playliste, najlepszy wynik, przycisk nowej gry
playlista : umila gre, zapycha UI
czas, najlepszy wynik przesunięty z góry ekranu na panel boczny : czystszy wygląd
dźwięki, muzyczka - jeszcze bardziej stymuluje receptory dopaminy by użytkownik dał mi $$$$$$$$$$$, po czasie mogą denerwować, dlatego oferuję playliste



oryginalne założenia projektu:
Trzy poziomy trudności do wyboru ( select  12 kart 6 par), 16 kart 8 par), 20 kart 10 par). Plansza
generowana w JavaScript pętlą ( for + append ), a nie wpisana ręcznie w HTML.
Karty tasowane losowo przy każdej nowej grze.
Kliknięcie odkrywa kartę. Po odkryciu dwóch kart: para zostaje odkryta na stałe, a niepasujące karty
zakrywają się po 1 sekundzie ( setTimeout ). W tym czasie nie można klikać kolejnych kart.
Licznik ruchów i stoper liczący czas gry ( setInterval ), uruchamiany przy pierwszym kliknięciu.
Po odkryciu wszystkich par: komunikat z czasem i liczbą ruchów, stoper zatrzymany.
Najlepszy wynik (najmniej ruchów) zapisywany osobno dla każdego poziomu w localStorage i
wyświetlany nad planszą.
Przycisk „Nowa graˮ w dowolnym momencie.
