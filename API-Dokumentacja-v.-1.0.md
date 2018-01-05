Dokumentacja API
-----

## Wstęp
Wszystkie żądania do API wysyłamy POST-em z nagłówkiem "application/json". 

## Zamówienia

#### `order/add` - dodanie zamówienia

Dodanie zamówienia do Subiekta do listy "Zamówienia od klientów". Metoda automatycznie tworzy zamówienie oraz sprawdza w bazie kontrahentów oraz towarowej czy istnieją rekordy o podanych "Symbolach". W przypadku gdy istnieje kontrahent o podanym symbolu lub NIP-ie zostaje od przypisany do zamówienia. W przypadku braku kontrahent jest automatycznie tworzony i dodawany bazy kontrahentów. W przypadku towarów również dana pozycja produktowa może zostać w przypadku gdy jest nie utworzona lecz wymaga to ustawieniu odpowiedniego parametru.

Utworzone zamówienie uruchamia rezerwację stanów magazynowych.

* **URL**
    
    **order/add**
    
    Przykład:
    
    `http://127.0.0.1/api-subiekt-gt/public/api/order/add`

* **Struktura danych**

    | Nazwa | Typ | Domyślnie | Wymagane |Opis |
    | --- | --- | --- | --- | --- |
    |**api_key**| String | \- |**tak** | klucz api |
    |**data**| Array | | \- | **tak** | zawiera kolekcje danych dotyczących zamówienia |
    |&nbsp;&nbsp;&nbsp;&nbsp;**comments** | String | null | nie | komentarze do zamówienia|
    |&nbsp;&nbsp;&nbsp;&nbsp;**reference** | String | \- | **tak** | referencja zamówienia np z systemu zewnętrznego|
    |&nbsp;&nbsp;&nbsp;&nbsp;**create_product_if_not_exists** | bool | false | nie | utworzenie automatycznie produktu jeśli nie odnajdzie w bazie|
    |&nbsp;&nbsp;&nbsp;&nbsp;**amount** | Float | \- | **tak** | kwota zamówienia |
    |&nbsp;&nbsp;&nbsp;&nbsp;**pay_type** | Enum | transfer | nie | rodzaj płatności za zamówienie dostępne typy<br/> `transfer`:zapłacono przelewem<br/> `cart`: centrum płatności kredytowych<br/> `money`:zapłacono gotówką<br/> `credit`:płatność z odroczonym terminem|
    |&nbsp;&nbsp;&nbsp;&nbsp;**customer** | Array | \- | **tak** | dane dotyczące klienta |
    |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**firstname** | String | \- | **tak** | imię |
    |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**lastname** | String | \- | **tak** | nazwisko |
    |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**email** | String | \- | **tak** | email |
    |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**address** | String | \- | **tak** | adres |
    |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**address_no** | Varchar(10) | \- | **tak** | numer budynku |

#### `order/makesaledoc` - przetworzenie zamówienia na dokument sprzedaży

### Pobranie zamówienia w postaci PDF-u

#### Przetworzenie zamówienia na dokument sprzedaży

## Towar 
## Kontrahenci
## Dokumenty