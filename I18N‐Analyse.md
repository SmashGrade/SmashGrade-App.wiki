# Vergleich von möglichen Packages für I18N
Die folgende Tabelle dient als kurzer Vergleich von 5 der beliebtesten I18N-Lösungen für React:
| Name | Stars | Forks | Contributors | Commits | Alter | Snyk Score |
| --- |-------|-------|--------------|---------|---------|------------|
| react-i18next | 8.5k  | 1k    | 177          | 1'630   | 8 years | 94/100     |
| FormatJS | 13.9k | 1.4k  | 283          | 4'688   | 9 years | 98/100     |
| react-native-localization | 893   | 120   | 41           | 239     | 8 years | 73/100     |
| typesafe-i18n | 1.8k  | 65    | 33           | 1'582   | 3 years | 81/100     |
| js-lingui | 3.9k  | 354 | 188 | 2'283   | 6 years | 95/100     |


Unter diesem [Link](https://npmtrends.com/@lingui/react-vs-react-i18next-vs-react-intl-vs-react-native-localization-vs-typesafe-i18n) sind die momentanen Downloads der Packages ersichtlich.

Basierend auf diesem Vergleich und der Anzahl Downloads entschied ich mich dazu `react-i18next` und `react-intl` genauer zu analysieren.

## Entscheid
Ich empfehle die Verwendung von `react-intl` da die mitgelieferte Funktionalität für unser Projekt Out-of-the-Box ausreichend ist und die Bundle Size vergleichsweise kleiner ist.

## Verwendung
Unter [FormatJS Components](https://formatjs.io/docs/react-intl/components) und [FormatJS Imperative API](https://formatjs.io/docs/react-intl/api) sind die wichtigsten Komponenten und Funktionen beschrieben.
Standardmässig falls möglich die Komponenten verwenden. Falls die Übersetzung nicht mit Komponenten realisiert werden kann, muss man die Funktion `useIntl()` verwenden.
Innerhalb der Übersetzung müssen immer die folgenden drei Properties gesetzt werden:
- `id`: Sollte im Kontext der Übersetzung vergeben werden
- `defaultMessage`: Die Fallback Übersetzung, immer in Deutsch angeben
- `description`: Eine ausführliche Beschreibung der Übersetzung in Deutsch

Übersetzungen extracten:  
```shell
npm run extract-de # extract German messages
npm run extract-en # extract English messages
npm run extract-fr # extract French messages
```
Übersetzungen kompilieren:  
```shell
npm run compile-de # compile German messages
npm run compile-en # compile English messages
npm run compile-fr # compile French messages
```