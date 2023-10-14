## Global SCSS
```PowerShell
body {
  font-family: 'Roboto', sans-serif;
}
```

## Colors SCSS
```PowerShell
:root {
  --header-bg: #C6264E;
  --color-text-heading: #FFFFFF;
  --color-primary: #C6264E;
  --color-bg-container: #FFFFFF;
  --font-family: 'Roboto';
  --color-link: #C6264E;
  --color-link-hover: #3D3D3C;
  --color-link-active: #95223F;
}
```


## ConfigProvider

```PowerShell
        <ConfigProvider
            theme={{
                components: {
                    Collapse: {
                        headerBg: 'var(--header-bg)',
                        colorTextHeading: 'var(--color-text-heading)',
                    },
                    Table: {
                        headerBg: 'var(--header-bg)',
                        colorTextHeading: 'var(--color-text-heading)',
                    },
                },
                token: {
                    colorPrimary: 'var(--color-primary)',
                    borderRadius: 12,
                    colorBgContainer: 'var(--color-bg-container)',
                    fontFamily: 'var(--font-family)',
                    colorLink: 'var(--color-link)',
                    colorLinkHover: 'var(--color-link-hover)',
                    colorLinkActive: 'var(--color-link-active)',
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



