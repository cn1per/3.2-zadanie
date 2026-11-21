# Rozbierz to – analiza błędów

## Błąd 1 – Timer i wątek interfejsu

**Co jest błędem?**

`System.Timers.Timer` wykonuje zdarzenie `Elapsed` na osobnym wątku. W kodzie próbuje bezpośrednio zmienić `StatusText.Text`, czyli element interfejsu Avalonia. Aktualizacja interfejsu powinna odbywać się na właściwym wątku UI.

**Kształt halucynacji:** Coś, co istnieje, użyte źle.

**Kiedy ujawni się błąd?**

Podczas uruchomienia aplikacji, kiedy timer wywoła zdarzenie `Elapsed`.

**Jak sprawdzić?**

Uruchomić aplikację, poczekać na zdarzenie timera i sprawdzić, czy pojawia się błąd dotyczący niewłaściwego wątku. Można również sprawdzić dokumentację Avalonia dotyczącą wątków.

**Porównanie z moim notatnikiem:**

W moim projekcie nie znalazłam `System.Timers.Timer`. Sprawdziłam pliki C# i nie ma w nich takiego mechanizmu, więc ten konkretny błąd nie występuje.

## Błąd 2 – Nieprawdziwy komentarz o obsłudze błędów

**Co jest błędem?**

Komentarz informuje, że obsługa błędów zapisu znajduje się w metodzie, ale w przedstawionym kodzie nie ma `try/catch`. Komentarz opisuje coś, czego kod faktycznie nie wykonuje.

**Kształt halucynacji:** Nieprawdziwe zdanie o kodzie.

**Kiedy ujawni się błąd?**

Podczas czytania i analizowania kodu. Nie trzeba uruchamiać aplikacji ani jej budować.

**Jak sprawdzić?**

Otworzyć metodę `SaveButton_Click` i sprawdzić, czy zawiera obsługę wyjątków.

**Porównanie z moim notatnikiem:**

W moim projekcie metoda `SaveNote_Click` zawiera `try/catch` oraz obsługę błędów zapisu. Potwierdziłam to przez sprawdzenie pliku `MainWindow.axaml.cs`.

## Błąd 3 – Nadpisywanie wcześniejszych notatek

**Co jest błędem?**

`File.WriteAllText(path, NoteBox.Text)` zastępuje całą zawartość wskazanego pliku nową treścią. W efekcie wcześniejsze notatki mogą zostać utracone, zamiast pozostać w pliku.

**Kształt halucynacji:** Istniejąca funkcja użyta niezgodnie z wymaganym zachowaniem programu.

**Kiedy ujawni się błąd?**

Po kilku zapisach, kiedy kolejne notatki zastąpią poprzednią zawartość pliku.

**Jak sprawdzić?**

Zapisać kilka różnych notatek, a następnie sprawdzić zawartość pliku. Wcześniejsze notatki powinny nadal być dostępne.

**Porównanie z moim notatnikiem:**

W moim projekcie metoda `Save` zapisuje całą kolekcję notatek w formacie JSON. Przed zapisem nowa notatka jest dodawana do listy zawierającej wcześniejsze notatki. Dlatego samo użycie `File.WriteAllText` nie powoduje tutaj utraty poprzednich notatek.