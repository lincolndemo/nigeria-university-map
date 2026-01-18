# Nigeria Map with Highlighted States and University Data

An interactive map of Nigeria with 17 specified states highlighted in blue, showing university information with Gold/Silver level indicators on hover.

## Preview

The map displays all 37 Nigerian states (including FCT), with the following 17 states highlighted in blue:

1. Lagos
2. Oyo
3. Borno
4. Rivers
5. Kano
6. Kaduna
7. FCT (Federal Capital Territory)
8. Enugu
9. Ogun
10. Sokoto
11. Kwara
12. Ondo
13. Osun
14. Cross River
15. Ebonyi
16. Anambra
17. Abia

All other states are displayed in white.

## University Data

When hovering over a state, the info box displays universities with their level:

| State | University | Level |
|-------|-----------|-------|
| Ondo | Achievers University, Ondo | Silver |
| Kaduna | Amadu Bello University, Kaduna | Silver |
| Kaduna | Kaduna State University | Gold |
| Ebonyi | Ebonyi State University | Silver |
| Lagos | Lagos State University | Gold |
| Oyo | Lead City University, Ibadan | Gold |
| Oyo | University of Ibadan | Silver |
| Kano | Maryam Abacha American University, Kano | Gold |
| Abia | Michael Okpara University of Agric, Abia | Gold |
| Anambra | Nnamdi Azikiwe University, Awka | Gold |
| Osun | Obafemi Awolowo University, Ile-Ife | Gold |
| Ogun | Olabisi Onabanjo University, Ogun | Silver |
| Rivers | Rivers State University | Gold |
| Rivers | University of Port Harcourt | Silver |
| FCT | University of Abuja | Gold |
| Cross River | University of Calabar Technology | Silver |
| Kwara | University of Ilorin, Kwara | Gold |
| Borno | University of Maiduguri, Borno | Gold |
| Enugu | University of Nigeria, Enugu | Silver |
| Sokoto | Usmanu Danfodiyo University, Sokoto | Silver |

## Files Included

- `nigeria_map.html` - The main HTML file with embedded CSS and JavaScript
- `nga_admin1.geojson` - GeoJSON data for Nigerian state boundaries

## Integration Options

### Option 1: Standalone Page

Simply copy both files (`nigeria_map.html` and `nga_admin1.geojson`) to your web server in the same directory.

### Option 2: Embed in Existing Website

1. **Add the required dependencies** to your HTML `<head>`:

```html
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
```

2. **Add the map container** to your HTML:

```html
<div id="map" style="width: 100%; height: 600px;"></div>
```

3. **Add the JavaScript code** (see `nigeria_map.html` for the complete script)

### Option 3: Using as a Component

You can extract the JavaScript and CSS into separate files for better organization:

- `nigeria_map.css` - Extract the `<style>` content
- `nigeria_map.js` - Extract the `<script>` content

## Customization

### Change Highlighted States

Edit the `highlightedStates` array in the JavaScript:

```javascript
const highlightedStates = [
    'Lagos',
    'Oyo',
    // Add or remove states as needed
];
```

### Add or Modify University Data

Edit the `schoolData` object in the JavaScript:

```javascript
const schoolData = {
    'Lagos': [
        { name: 'Lagos State University', level: 'gold' },
        { name: 'Another University', level: 'silver' }
    ],
    // Add more states and universities
};
```

### Change Colors

Modify the CSS or the `getStyle` function:

```javascript
function getStyle(feature) {
    const stateName = feature.properties.adm1_name;
    const isHighlighted = highlightedStates.includes(stateName);
    
    return {
        fillColor: isHighlighted ? '#3498db' : '#ffffff', // Change colors here
        weight: 1.5,
        opacity: 1,
        color: '#666',
        fillOpacity: isHighlighted ? 0.8 : 0.9
    };
}
```

### Available State Names

The GeoJSON uses these exact state names (case-sensitive):

- Abia
- Adamawa
- Akwa Ibom
- Anambra
- Bauchi
- Bayelsa
- Benue
- Borno
- Cross River
- Delta
- Ebonyi
- Edo
- Ekiti
- Enugu
- Federal Capital Territory
- Gombe
- Imo
- Jigawa
- Kaduna
- Kano
- Katsina
- Kebbi
- Kogi
- Kwara
- Lagos
- Nasarawa
- Niger
- Ogun
- Ondo
- Osun
- Oyo
- Plateau
- Rivers
- Sokoto
- Taraba
- Yobe
- Zamfara

## Features

- **Interactive**: Hover over states to see university information with Gold/Silver levels
- **Responsive**: Works on desktop and mobile devices
- **Zoom & Pan**: Navigate the map with zoom controls or mouse/touch gestures
- **Click to Zoom**: Click on any state to zoom in
- **Legend**: Clear legend showing Gold Level and Silver Level indicators

## Browser Support

Works in all modern browsers:
- Chrome
- Firefox
- Safari
- Edge

## License

The GeoJSON data is from the Humanitarian Data Exchange (HDX) and is licensed under Creative Commons Attribution 4.0 International.
