## Global SCSS
```PowerShell
body {
  font-family: 'Roboto', sans-serif;
}
```

## Colors Module SCSS

Inspiriert von: [Using SASS variables in your React components](https://medium.com/@UReyesMeUp/using-sass-variables-in-your-react-components-e3813a6cc81e)



```PowerShell
$colorPrimary: #C6264E;
$colorTextHeading: #FFFFFF;
$colorBgContainer: #FFFFFF;
$colorLink: #C6264E;
$colorLinkHover: #3D3D3C;
$colorLinkActive: #95223F;

:export {
  colorPrimary: $colorPrimary;
  colorTextHeading: $colorTextHeading;
  colorBgContainer: $colorBgContainer;
  colorLink: $colorLink;
  colorLinkHover: $colorLinkHover;
  colorLinkActive: $colorLinkActive;
}

```


## ConfigProvider

```PowerShell

import colors from './colors.module.scss';
// ...
// ...
        <ConfigProvider
            theme={{
                components: {
                    Collapse: {
                        headerBg: colors.colorPrimary,
                        colorTextHeading: colors.colorTextHeading,
                    },
                    Table: {
                        headerBg: colors.colorPrimary,
                        colorTextHeading: colors.colorTextHeading,
                    },
                },
                token: {
                    colorPrimary: colors.colorPrimary,
                    borderRadius: 12,
                    colorBgContainer: colors.colorBgContainer,
                    fontFamily: 'Roboto',
                    colorLink: colors.colorLink,
                    colorLinkHover: colors.colorLinkHover,
                    colorLinkActive: colors.colorLinkActive,
                },
            }}
        >
            <App />
        </ConfigProvider>
``` 


## Farbschema

| Farbvariable   | Hex-Wert  |
| -------------- | --------- | 
| Primary        | `#C6264E` | 
| On Primary     | `#FFFFFF` | 
| Secondary      | `#95223F` | 
| On Secondary   | `#FFFFFF` | 
| Background     | `#E4E4E4` | 
| On Background  | `#3D3D3C` |
| Neutral 300    | `#f2f2f2` | 
| Neutral 200    | `#f9f9f9` | 


| primary & secondary   | background & neutrals  |
| -------------- | --------- | 
| ![image](https://github.com/SmashGrade/SmashGrade-App/assets/111414152/bf426044-e1c6-4909-8628-fb6f69de734f)| ![image](https://github.com/SmashGrade/SmashGrade-App/assets/111414152/8773f9bb-3f4c-4a55-aa32-8a8be5777a1a) | 



## SCSS Styles in React-Komponenten

![image](https://github.com/SmashGrade/SmashGrade-App/assets/111414152/9a37f656-4849-4d49-b01a-387b9368c444)

Hier siehst du die Struktur einer typischen React-Komponente in unserem Projekt. Für den richtigen Import und Nutzung der Styles beachte folgende Punkte:
- Die SCSS-Dateien sollten `.module.scss` im Namen haben (z.B., `SelectWithTitle.module.scss`). Nur so funktioniert das Autocomplete korrekt und aktiviert den lokalen Gültigkeitsbereich für CSS-Klassennamen.

- Importiere die Styles mit folgender Syntax:
```javascript
import styles from './SelectWithTitle.module.scss';
```

- Um auf SCSS-Elemente zuzugreifen, verwende das styles-Objekt:
```javascript
<div className={styles.selectWithTitleContainer}>
  {/* Hier dein Inhalt */}
</div>
```

- Beim Definieren der SCSS-Elemente verwende immer **camelCase**. Das erleichtert den Zugriff über das styles-Objekt in React. Zum Beispiel:

Durch diese Vorgehensweise werden Styles auf die jeweilige Komponente beschränkt, was Namenskonflikte vermeidet.