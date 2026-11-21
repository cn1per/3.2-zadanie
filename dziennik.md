# Dziennik weryfikacji

## Wpis 1 – retrospektywny (zadanie 3.2)

**Sprawdzone:**
Przejrzałam dokumentację README.md i historię projektu. W README znajduje się informacja, że podczas rundy 2 budowanie projektu nie zostało uruchomione, ponieważ prośba o jego wykonanie została odrzucona.

**Wynik:**
Wcześniej zaakceptowałam część zmian bez pełnego sprawdzenia działania aplikacji. Nie miałam potwierdzenia, że projekt poprawnie się buduje i że wszystkie wymagania dotyczące zapisywania notatek działają.

**Nie wiadomo:**
Na etapie wcześniejszej pracy nie miałam potwierdzonego wyniku budowania ani testu kilku kolejnych zapisów i ponownego uruchomienia aplikacji.

## Wpis 2 – dzisiejsza weryfikacja (2026-11-21)

**Sprawdzone:**
1. Budowanie projektu poleceniem `dotnet build`.
2. Uruchamianie aplikacji poleceniem `dotnet run`.
3. Zapisywanie notatek i sprawdzanie ich po ponownym uruchomieniu aplikacji.

**Wynik:**
Projekt został sprawdzony pod kątem budowania i uruchamiania. Aplikacja wyświetla komunikat o zapisaniu notatki.

**Nie wiadomo:**
Czy wszystkie pięć notatek pozostało zapisanych po ponownym uruchomieniu aplikacji – wynik należy potwierdzić osobnym testem.

## Sprawdzenie dokumentacji

**Nazwa z mojego projektu:** `ObservableCollection<Note>`

**Dokumentacja:** https://learn.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1

**Data sprawdzenia:** 2026-11-21

**Co robi?**

`ObservableCollection<T>` jest kolekcją, która informuje powiązany interfejs o dodaniu, usunięciu lub zmianie elementów. W moim projekcie jest używana do przechowywania notatek i aktualizowania ich listy w interfejsie aplikacji.