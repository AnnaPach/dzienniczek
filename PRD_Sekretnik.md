# PRD — Sekretnik

**Wersja:** 1.0  
**Data:** 2026-05-29  
**Autor:** —  
**Status:** Szkic

---

## 1. Cel produktu

Sekretnik to prywatna aplikacja-dzienniczek, która pozwala użytkowniczce codziennie zapisywać myśli, przeżycia i notatki. Priorytetem pierwszej wersji jest prostota: dodaj wpis, przejrzyj listę, wróć do wybranego dnia. Bez rejestracji, bez chmury — tylko tekst i cisza.

---

## 2. Kontekst i motywacja

Aplikacja nie istnieje — budujemy ją od zera. Punkt wyjścia to wersja MVP działająca lokalnie (dane w pamięci przeglądarki lub pliku lokalnym), która w przyszłości zostanie rozbudowana o bazę danych, logowanie i analizę AI.

---

## 3. Użytkownik docelowy

Jedna użytkowniczka (właścicielka aplikacji), która chce mieć prywatne, estetyczne miejsce do codziennych zapisków na telefonie lub komputerze.

---

## 4. Stack technologiczny

| Warstwa | Technologia |
|---|---|
| Frontend | React (Vite lub Create React App) |
| Backend | Node.js + Express |
| Przechowywanie danych (v1.0) | localStorage przeglądarki (bez backendu w MVP) |
| Routing | React Router v6 |
| Stylowanie | CSS Modules lub Tailwind CSS |

---

## 5. Zakres wersji 1.0 (MVP)

### Co wchodzi w zakres
- Trzy ekrany: Lista wpisów, Nowy/Edycja wpisu, Podgląd wpisu
- Każdy wpis zawiera: **tytuł**, **treść** (nieograniczona), **datę**, **nastrój** (skala)
- Zapis wpisów lokalnie (localStorage)
- Minimalistyczny, czytelny interfejs

### Co NIE wchodzi w zakres v1.0
- Logowanie / rejestracja
- Baza danych w chmurze
- Analiza AI / podsumowania
- Wyszukiwanie i filtrowanie
- Zdjęcia w wpisach
- Eksport danych

---

## 6. Ekrany i funkcjonalności

### Ekran 1 — Lista wpisów

**Cel:** Szybki przegląd wszystkich zapisanych wpisów.

| Element | Opis |
|---|---|
| Nagłówek | Nazwa „Sekretnik" |
| Lista wpisów | Każdy element: data + tytuł wpisu + ikona nastroju |
| Grupowanie | Wpisy pogrupowane według miesiąca (np. „MAJ 2026") |
| Przycisk nowego wpisu | Przycisk „+" w prawym dolnym rogu |
| Stan pusty | Krótki komunikat zachęcający do pierwszego wpisu |

**Akcje:**
- Kliknięcie wpisu → Ekran 3 (Podgląd)
- Kliknięcie „+" → Ekran 2 (Nowy wpis)

---

### Ekran 2 — Edycja wpisu

**Cel:** Swobodne pisanie nowego wpisu lub edytowanie istniejącego.

| Element | Opis |
|---|---|
| Data | Automatycznie uzupełniana dzisiejszą datą (nieedytowalna w v1.0) |
| Pole tytułu | Krótkie pole tekstowe, wymagane |
| Pole treści | Duże pole wieloliniowe, bez limitu znaków, wymagane |
| Skala nastroju | 5 opcji do wyboru: 😞 😕 😐 🙂 😄 (lub analogiczne ikony/kolory) |
| Przycisk zapisu | „Zapisz" — aktywny gdy tytuł i treść wypełnione |
| Przycisk anulowania | Cofnięcie bez zapisywania |

**Akcje:**
- Zapisz → wpis trafia na listę, powrót do Ekranu 1
- Anuluj → powrót bez zmian (z potwierdzeniem jeśli są niezapisane zmiany)

---

### Ekran 3 — Podgląd wpisu

**Cel:** Spokojne czytanie wybranego wpisu.

| Element | Opis |
|---|---|
| Data wpisu | Pełna data (np. „29 maja 2026, czwartek") |
| Tytuł | Wyeksponowany, serif |
| Nastrój | Ikona/kolor odpowiadający wybranej wartości skali |
| Treść | Pełny tekst, czytelna typografia, duży line-height |
| Przycisk edycji | Ikonka ołówka → otwiera Ekran 2 z tym wpisem |
| Przycisk usunięcia | Ikonka kosza + modal z potwierdzeniem |
| Nawigacja wstecz | Strzałka „←" → powrót do Listy |

---

## 7. Design i styl

### Paleta kolorów (na podstawie inspiracji)

| Token | Kolor | Zastosowanie |
|---|---|---|
| `--bg-primary` | `#F5F2EE` (kremowa biel) | Tło ekranów |
| `--bg-card` | `#FFFFFF` | Karty wpisów |
| `--text-primary` | `#1A1A1A` (głęboka czerń) | Nagłówki, treść |
| `--text-secondary` | `#8A7E74` (ciepły szary) | Daty, podpisy |
| `--accent` | `#5C3D2E` (głęboki brąz) | Przyciski CTA, aktywne elementy |
| `--accent-light` | `#E8DDD5` (jasny beż) | Hover, tło kart |
| `--danger` | `#C0392B` | Przycisk usunięcia |

### Typografia
- Nagłówki: serif (np. *Playfair Display* lub *Lora*)
- Treść: sans-serif (np. *Inter* lub *DM Sans*), rozmiar min. 16px
- Duże odstępy między wierszami (line-height ~1.7) dla czytelności

### Ogólne zasady UI
- Dużo białej przestrzeni — brak zagęszczonych elementów
- Brak ozdobnych ikon — tylko funkcjonalne
- Animacje subtelne (fade-in przy ładowaniu listy)
- Responsywność: mobile-first, ale działa też na desktop

---

## 8. Nawigacja

```
[Lista wpisów] ──(klik wpisu)──▶ [Podgląd wpisu] ──(edytuj)──▶ [Edycja wpisu]
      │                                  │                              │
      └──────────(przycisk +)────────────┼──────────────────────────────┘
                                         └──(zapisz/anuluj)──▶ [Lista wpisów]
```

Dolna nawigacja (opcjonalnie): ikony Lista | Nowy wpis

---

## 9. Przechowywanie danych (v1.0)

Dane zapisywane lokalnie w `localStorage` przeglądarki w formacie JSON:

```json
{
  "entries": [
    {
      "id": "uuid-v4",
      "date": "2026-05-29",
      "title": "Tytuł wpisu",
      "content": "Treść wpisu bez limitu znaków...",
      "mood": 4
    }
  ]
}
```

**Skala nastroju:** liczba całkowita 1–5, gdzie 1 = bardzo zły, 5 = bardzo dobry.

> **Uwaga:** Dane nie są synchronizowane między urządzeniami — to celowe ograniczenie v1.0. Dane znikną po wyczyszczeniu localStorage.

---

## 10. Kolejne etapy (poza MVP)

| Etap | Zakres |
|---|---|
| **v1.1** | Wyszukiwanie wpisów po słowie kluczowym |
| **v2.0** | Backend + baza danych (np. Supabase), synchronizacja między urządzeniami |
| **v2.1** | Logowanie (email + hasło, opcjonalnie social login) |
| **v3.0** | Integracja AI: analiza nastroju, tygodniowe/miesięczne podsumowania wpisów |

---

## 11. Otwarte pytania

Brak — wszystkie kluczowe decyzje podjęte. PRD gotowe do implementacji.

---

*Ostatnia aktualizacja: 2026-05-29*
