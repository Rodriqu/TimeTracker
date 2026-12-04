# TimeTracker

Aplikacja na Androida (Java, AndroidX, Room, ViewBinding, Gradle) do codziennego śledzenia czasu poświęcanego na zadania.

Główne elementy:

- Warstwa danych (AppDatabase, TaskMain, TaskDay, TaskLog, DAO) - lokalna baza Room (SQLite) rozdzielająca definicje zadań, dzienne podsumowania i wpisy logów
- Logika i stan (TasksViewModel, LiveData, TaskComparators) - obsługa operacji bazodanowych poza wątkiem głównym, przełączanie dat oraz cykliczne sortowanie listy (nazwa, czas rosnąco/malejąco, tryb smart)
- Interfejs i interakcje (TasksFragment, TaskAdapter, TimeEditText) - lista zadań w RecyclerView, własny komponent wpisywania godzin i minut, wybór daty (DatePickerDialog) oraz dialogi dodawania, edycji i logowania czasu (AddTaskDialogFragment, EditTaskDialogFragment, LogTaskDialogFragment)

Obsługa na liście zadań: kliknięcie otwiera logowanie czasu, długie przytrzymanie otwiera edycję, a przesunięcie w lewo lub prawo (ItemTouchHelper) szybko odejmuje lub dodaje skonfigurowany krok czasu (updateLeft / updateRight).

Makieta interfejsu (wireframe) znajduje się w pliku TimeTracker-Wireframe-v1.pdf.

Uruchomienie: otworzyć projekt w Android Studio (minSdk 26 / Android 8.0, targetSdk 34) i uruchomić na emulatorze lub telefonie.
