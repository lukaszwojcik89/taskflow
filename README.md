# TaskFlow

Aplikacja webowa do zarządzania czasem, notatkami i zadaniami. Intuicyjny interfejs pozwalający na efektywną organizację pracy i śledzenie postępów.

## Funkcjonalności

- **Zarządzanie zadaniami** - tworzenie, edytowanie i usuwanie zadań
- **System kategorii** - organizacja zadań w kategorie
- **Dziennik notatek** - prowadzenie dziennika z notatkami datowanymi
- **Konta użytkowników** - rejestracja i logowanie
- **Profil użytkownika** - zarządzanie danymi profilowymi
- **Responsywny interfejs** - aplikacja dostępna na wszystkich urządzeniach

## Technologie

- **Backend**: Django, Python
- **Frontend**: HTML, CSS (Tailwind CSS)
- **Baza danych**: SQLite
- **Pakiety**: Django Templates, Forms

## Wymagania

- Python 3.8+
- pip lub poetry
- SQLite (domyślnie)

## Instalacja

1. Sklonuj projekt:
```bash
git clone <repository-url>
cd taskflow
```

2. Utwórz wirtualne środowisko:
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows
```

3. Zainstaluj zależności:
```bash
pip install -r requirements.txt
```

4. Przeprowadź migracje bazy danych:
```bash
python manage.py migrate
```

5. Utwórz konto superużytkownika:
```bash
python manage.py createsuperuser
```

## Uruchomienie

Uruchomi deweloperski serwer:
```bash
python manage.py runserver
```

Aplikacja będzie dostępna pod adresem: `http://localhost:8000`

Panel administracyjny: `http://localhost:8000/admin`

## Struktura projektu

```
taskflow/
├── accounts/          # Zarządzanie użytkownikami
│   ├── models.py      # Modele użytkowników
│   ├── views.py       # Widoki logowania i rejestracji
│   ├── forms.py       # Formularze autoryzacji
│   └── templates/     # Szablony kont
├── journal/           # Moduł dziennika notatek
│   ├── models.py      # Model notatek
│   ├── views.py       # Widoki notatek
│   └── templates/     # Szablony dziennika
├── todos/             # Moduł zarządzania zadaniami
│   ├── models.py      # Modele zadań i kategorii
│   ├── views.py       # Widoki zadań
│   └── templates/     # Szablony zadań
├── main/              # Główny content aplikacji
│   ├── views.py       # Widoki główne
│   ├── static/        # Zasoby statyczne
│   └── templates/     # Szablony główne
├── config/            # Konfiguracja Django
│   ├── settings.py    # Ustawienia projektu
│   ├── urls.py        # Routing projektu
│   └── wsgi.py        # Konfiguracja WSGI
├── manage.py          # Narzędzie zarządzania Django
└── requirements.txt   # Zależności projektu
```

## Przepływ aplikacji

**Strona główna** (/)
- Pulpit bez autentykacji
- Przycisk logowania/rejestracji

**Rejestracja** (/accounts/register)
- Formularz nowego konta
- Walidacja danych

**Logowanie** (/accounts/login)
- Formularz autentykacji
- Zarządzanie sesją

**Panel użytkownika** (/dashboard)
- Przegląd aktualnych zadań
- Link do dziennika notatek

**Zadania** (/todos)
- Lista wszystkich zadań
- Filtrowanie po kategoriach
- Dodawanie, edytowanie, usuwanie

**Dziennik** (/journal)
- Historia notatek
- Przeglądanie szczegółów
- Tworzenie nowych wpisów

## Opcje konfiguracyjne

Edytuj plik `labb.yaml` lub zmienne środowiskowe:

- `DEBUG` - Tryb debug (development only)
- `SECRET_KEY` - Klucz bezpieczeństwa
- `ALLOWED_HOSTS` - Dozwolone hosty
- `DATABASE_URL` - Adres bazy danych

## Licencja

Projekt jest dostępny na zasadach MIT License

## Kontakt

Aby zgłosić błędy lub sugestie, proszę otworzyć issue w repozytorium.
