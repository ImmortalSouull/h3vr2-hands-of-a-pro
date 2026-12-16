# H3VR2: Hands of a Pro

[English](README.md) | [Русский](README.ru.md) | **Polski** | [Deutsch](README.de.md) | [Español](README.es.md)

Taktyczne animacje dłoni do **Hot Dogs, Horseshoes & Hand Grenades 2** (wersja na Quest, w którą gra się na PC przez **Venture**).
Wirtualne dłonie trzymają każdą broń jak zawodowiec: palce zaciskają się na modelu konkretnej broni, kciuk leży
wzdłuż szkieletu albo na bezpieczniku, ręka wspierająca obejmuje rękę strzelającą, a przeładowania i obsługa broni mają własne ruchy.

![Hands of a Pro](docs/images/00_cover.jpg)

**Aktualna wersja: 0.5.2** (pre-release). Pobieranie: [Releases](https://github.com/ImmortalSouull/h3vr2-hands-of-a-pro/releases) · Nexus Mods (link pojawi się poniżej, gdy strona gry zostanie zatwierdzona).

> Ten mod powstał z pomocą AI (Claude) pod kierunkiem autora i został przez autora przetestowany. Nie jest powiązany
> z twórcami gry. Nie przechowujemy tu ani nie rozpowszechniamy żadnych plików gry.

## Co robi mod

**Profesjonalny chwyt każdej broni**
- Nowe ułożenia palców dla każdej broni palnej w grze, zaciśnięte na modelu właśnie tej broni (palce nie wiszą w powietrzu i nie wchodzą w broń).
- Dyscyplina spustu: gdy palec nie jest na spuście, wskazujący leży wzdłuż szkieletu; dotknij spustu i od razu tam jest.
- Kciuk wyciągnięty wzdłuż szkieletu (w 1911: na bezpieczniku; w karabinach: przy przełączniku rodzaju ognia).
- Pistolet oburącz: ręka wspierająca obejmuje rękę strzelającą, kciuki do przodu; rewolwery: kciuki skrzyżowane nisko.
- C-clamp na łożach z szynami (M4, SCAR...): kciuk na górze, dłoń z boku.
- Wolny chwyt: łoże, pompkę, zamek i rączkę przeładowania można złapać z każdej strony; palce dopasowują się do części.
- Zaciśnięcie dłoni przy odrzucie zależy od kalibru.

**Przeładowania i obsługa broni**
- Zamek, pompka i rączka przeładowania są trzymane mocnym chwytem, gdy się poruszają; zamek Mosina szarpany całą dłonią.
- Akcenty na własnych akcjach gry: zwalnianie magazynka, zatrzask zamka, kurek, sprawdzenie komory (press-check).
- Pusty magazynek / zamek na zatrzasku: krótkie drgnięcie, potem kciuk wędruje do zwalniacza magazynka.
- Magazynki, naboje, speedloadery i łódki trzymane jak u zawodowca (wskazujący wzdłuż magazynka pistoletu).

**Noże i triki**
- Noże: kciuk na grzbiecie, chwyt odwrotny; karambit kręci się na palcu jak rewolwer (przytrzymaj A+B / X+Y i obracaj nadgarstkiem).
- Wskaż i rzuć: wskaż pustą ręką, rzuć nożem drugą, a poleci tam, gdzie wskazałeś
  (pomaga tylko rzutowi, który i tak leci w tę stronę, maksymalnie o 25°, z twoją własną prędkością rzutu).
- Moneta tocząca się po kostkach, karty-klucze między dwoma palcami, narzędzia w roboczym chwycie.

**Żywe dłonie**
- Dłonie układają się przed chwytem, puszczają ostro przy rzucie i płynnie, gdy coś odkładasz.
- Spokojna dłoń „w gotowości” w spoczynku, rzadkie subtelne ruchy palców, gesty sił specjalnych z prawdziwego ułożenia twoich palców na kontrolerze.
- Reakcje tylko w palcach: wzdrygnięcie po trafieniu, drżenie przy niskim zdrowiu; w slow-mo animacje zwalniają.
- Słabe stuknięcia wibracji przy akcentach (można wyłączyć).

**Ustawienia w Mod Managerze**
Wszystko można wyłączyć i dostroić suwakami na stronie moda w **H3VR2 Mod Manager** albo w `prohands.cfg`
(gra wczytuje go ponownie co sekundę, zmiany działają w trakcie gry).

![](docs/images/manager_prohands_settings_pl.jpg)

| | |
|---|---|
| ![](docs/images/g1_glock_grab.gif) | ![](docs/images/g3_mosin_bolt.gif) |
| ![](docs/images/g4_shotgun_pump.gif) | ![](docs/images/g5_m4.gif) |

Vanilla obok Hands of a Pro (rendery z PC na tym samym silniku):

![Glock](docs/images/01_glock_two_hands.jpg)
![M4](docs/images/04_m4_trigger.jpg)

## Wymagania

- Własna, kupiona kopia H3VR2, wersja gry **20261210B**, zainstalowana w **Venture 0.3.0 (Alpha)** na PC z Windows.
- **Tylko PC / Venture.** Nie działa na samodzielnym Quest.
- Działa razem z naszymi innymi modami do H3VR2 (Cursed, H3MP2).

## Instalacja

**Opcja 1 — Mod Manager z Hands of a Pro (najprościej).** Pobierz `H3VR2-Mod-Manager-prohands-1.1.8.zip`, rozpakuj i uruchom `Setup.exe` ze środka, naciśnij
**Install** (Zainstaluj): wgra do gry loader modów i Hands of a Pro (oryginalny plik gry zostaje zachowany). Uruchom H3VR2 w Venture.

**Opcja 2 — sam mod.** Pobierz `prohands.qmod`. Zainstaluj [H3VR2 Mod Manager](https://github.com/ImmortalSouull/h3vr2-mod-manager)
(instalator bez modów), a potem otwórz w nim `prohands.qmod` (dwuklik albo **Add mod**).

Sprawdzenie: w logu Venture (`%LOCALAPPDATA%\Venture\logs\runtime-com.rustltd.h3vr2.log`) są linie z `[ProHands]`.

## Znane ograniczenia

- Powiązany z wersją gry 20261210B: po aktualizacji gry potrzebny jest nowy build (Mod Manager o tym poinformuje).
- 0.5.1 naprawia przenikanie palców przez broń przy chwycie ręką wspierającą, a 0.5.2 opuszki palców wchodzące w główny chwyt; triki z nożami i monetą były testowane mniej niż broń.
- Własne pozy gry dla akcji (zwalnianie magazynka, zatrzask zamka...) pozostają z gry; mod je tylko uzupełnia.

## Zgłaszanie błędów

Komentarze / zakładka Bugs na Nexus Mods albo Discord **immortal_souul**. Dołącz log Venture i napisz, jaka broń i jaki chwyt.

## Jak powstał ten mod (jak użyto AI)

Kod moda napisał asystent AI **Claude** (Anthropic) pod moim kierunkiem. Ja ustaliłem styl
(chwyty „na poziomie Johna Wicka”, nowa poza dla każdej broni, C-clamp, żadnych automatycznych akcji), podjąłem wszystkie decyzje projektowe
i testowałem w goglach, z nagraniami po każdej sesji. AI napisało mod w C++ oraz narzędzia offline,
które odczytują własne modele gry i pozy dłoni, żeby dopasować palce do każdej broni, i poprawiało to, co znalazłem w testach.
Mod nie zawiera grafiki, modeli, tekstur ani dźwięku wygenerowanych przez AI; zrzuty ekranu pochodzą z mojej własnej rozgrywki, a rendery z PC
przedstawiają modele z gry.

## Licencja

© 2026 ImmortalSouull. Wszelkie prawa zastrzeżone — ten mod **nie jest open source**. Jest publikowany tylko tutaj na GitHubie i na
swojej stronie Nexus Mods. Możesz w niego grać, pokazywać go w filmach i na streamach (podając nazwę moda, jego autora ImmortalSouull i
stronę, z której go pobrałeś, z linkiem) oraz dodawać go do Nexus Collections. Ponowne wrzucanie, zmienione wersje, tłumaczenia
i wykorzystywanie kodu wymagają mojej zgody — Discord: **immortal_souul**. Pełne warunki: [LICENSE](LICENSE);
elementy zewnętrzne: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
