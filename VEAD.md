# Vead ja parandused

## Struktuur

`main.jsx` → `FavoritesProvider` (lemmikute olek) → `App` (otsing, kategooria, lemmikute filter) → `Header` (loeb Context'ist) ja `CourseList` → `CourseCard`.
Props'id liiguvad `App` → `CourseList` → `CourseCard`. Lemmikud liiguvad Context'i kaudu.

## Vead

**1. Kaardil puudus nimetus ja kestus** (`CourseList.jsx`, `CourseCard.jsx`)
`CourseList` andis propsid `courseName` ja `duration`, aga `CourseCard` ootas `name` ja `length`. Nimed ei klappinud, seega olid väärtused `undefined`.
Parandus: mõlemas kasutan `title` ja `duration`.

**2. Otsing ei töötanud** (`App.jsx`)
Otsinguvälja `onChange` kutsus `setCategory`, mitte `setSearch`. Otsing ei muutunud ja tippimine rikkus kategooria.
Parandus: `setSearch(event.target.value)`.

**3. Päis ja kaardid ei jaganud lemmikuid** (`App.jsx`, `main.jsx`)
`FavoritesProvider` ümbritses ainult `Header`'it, seega kaardid kasutasid Context'i vaikeväärtust ja päis oma eraldi olekut ("Lemmikuid: 0" alati).
Parandus: Provider on nüüd `main.jsx`-is kogu `App`-i ümber.

**4. "Ainult lemmikud" näitas tühja nimekirja** (`App.jsx`)
Filter oli `course => false`, mis viskab kõik välja.
Parandus: `favorites.includes(course.id)` samas filtris otsingu ja kategooriaga.

## Testitud

Otsing nime järgi, kategooria + otsing koos, kaks lemmikut lisatud, üks eemaldatud, "Ainult lemmikud" vaade ja päise lemmikute arv. Kõik töötas õigesti.