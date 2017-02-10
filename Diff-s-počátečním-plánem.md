Chybějící funkcionalita oproti počátečnímu zadání:
> Poznámka: tento dokument pouze shrnuje funkce, které se nebyly vytvořeny, ale byly požadovány. Pro seznam bugů, > rozpracovaných funkcí atd. viz issue "Chybějící a rozpracovaná funkcionalita".

***
[AD5.1] = odkaz na položku 5.1 v zadání projektu ( [link: ](https://docs.google.com/document/d/1_00k1L35m_Cpdo8UKhU4b7NI-FrsX3ZrJyKAVyQi0Lo/edit?usp=sharing) )
***

- [AD2] Vytvoření synchronizovacího serveru s DB, napojení aplikace na tuto DB, implementace online synchronizace (automatická při připojení klienta na Internet)
- [AD3] Vše splněno až na vyladění až plné zprovoznění DB (viz issue). Nutno dodělat landscape pohledy aktivit.
- [AD4] Vytvoření systému pro zpracování zpětné vazby od uživatelů (např. možnost z aplikace odeslat hodnocení a komentář)
- [AD5.1]Aplikace by měla dle zadání rozlišovat různé role uživatelů, např. vedoucí, který zadává práce a podřízení, kteří je vykonávají. Na toto je DB připravena (entita UserRole) ovšem logika v kodu není zpracovaná. Současný stav aplikace nabízí všem uživatelům všechny dostupné funkce a role nejsou uvažovány.
- [AD5.2,5.3,5.5] Nezahrnuto.
- [AD5.4] Vyjímky jsou plně implementovány, chybí pouze dokončit příslušná aktivita. Nejsou uvažovány např. státní svátky apod.
