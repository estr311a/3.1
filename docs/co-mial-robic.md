# Co miał robić minutnik

## Co robi

1. Program pozwala ustawić czas pracy i przerwy przed startem; początkowo są to 25 i 5 minut.
2. Program pozwala uruchomić i wstrzymać odliczanie oraz zresetować je do początku fazy pracy.
3. Program pokazuje pozostały czas w formacie `mm:ss` oraz bieżący stan pracy albo przerwy.
4. Po zakończeniu pracy program sam rozpoczyna przerwę, a po jej zakończeniu sam rozpoczyna kolejny czas pracy.
5. Program pokazuje liczbę ukończonych cykli i dopisuje zakończony cykl do historii z godziną `HH:mm`.

## Czego nie robi

- Program nie odtwarza dźwięku przy zmianie fazy.
- Program nie zachowuje ustawień ani historii cykli po zamknięciu.

## Po czym poznam

1. Kiedy uruchomię program po raz pierwszy, to zobaczę czas pracy `25:00` oraz pola z wartościami 25 i 5.
2. Kiedy ustawię czas pracy na 1 minutę i nacisnę Start, to zobaczę odliczanie `01:00`, przycisk Pauza i zablokowane pola czasu.
3. Kiedy wstrzymam odliczanie i odczekam dwie sekundy, to wyświetlany czas się nie zmieni; po wznowieniu odliczanie będzie kontynuowane.
4. Kiedy skończy się jednominutowy czas pracy, to program bez klikania przejdzie do przerwy i pokaże `01:00`.
5. Kiedy skończy się jednominutowa przerwa po tej pracy, to licznik wzrośnie o jeden, historia pokaże wpis z godziną i numerem cyklu, a program rozpocznie kolejny czas pracy.

## Do ustalenia

- Czy Reset ma zerować licznik ukończonych cykli i historię? Obecnie wraca do fazy pracy i jej ustawionego czasu, ale zachowuje licznik oraz wpisy historii. Nie ma zapisu, czy taki wybór był zamierzony.
