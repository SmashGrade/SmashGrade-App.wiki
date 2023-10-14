## Global SCSS
```PowerShell
body {
  font-family: 'Roboto', sans-serif;
}
```

## Colors SCSS
```PowerShell
:root {
  --headerBg: #C6264E;
  --colorTextHeading: #FFFFFF;
  --colorPrimary: #C6264E;
  --colorBgContainer: #FFFFFF;
  --colorLink: #C6264E;
  --colorLinkHover: #3D3D3C;
  --colorLinkActive: #95223F;
}
```


## ConfigProvider

```PowerShell
        <ConfigProvider
            theme={{
                components: {
                    Collapse: {
                        headerBg: 'var(--headerBg)',
                        colorTextHeading: 'var(--colorTextHeading)',
                    },
                    Table: {
                        headerBg: 'var(--headerBg)',
                        colorTextHeading: 'var(--colorTextHeading)',
                    },
                },
                token: {
                    colorPrimary: 'var(--colorPrimary)',
                    borderRadius: 12,
                    colorBgContainer: 'var(--colorBgContainer)',
                    fontFamily: 'Roboto',
                    colorLink: 'var(--colorLink)',
                    colorLinkHover: 'var(--colorLinkHover)',
                    colorLinkActive: 'var(--colorLinkActive)',
                },
            }}
        >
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



## Styles SCSS
Wenn du mit Styles in React-Komponenten arbeitest, stelle sicher, dass du sie mit der folgenden Syntax importierst:

```javascript
import styles from './SelectWithTitle.module.scss';
```

Achte darauf, dass deine SCSS-Dateien einen .module in ihrem Namen haben (z.B., SelectWithTitle.module.scss), um den lokalen Gültigkeitsbereich für CSS-Klassennamen zu aktivieren. Um auf SCSS-Elemente zuzugreifen, verwende das styles-Objekt, so wie hier gezeigt:

```javascript
<div className={styles.selectWithTitleContainer}>
  {/* Hier dein Inhalt */}
</div>
```

Dieser Ansatz hält deine Styles auf die Komponente beschränkt und hilft, Namenskonflikte zu vermeiden.