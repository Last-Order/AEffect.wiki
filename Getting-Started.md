## Getting Started

In this documentation, we assume that you are familiar with JavaScript.

TypeScript is the best choice to work with AEffect.

## Installation
```bash
cd ./your-project-directory
npm init
npm install aeffect # for npm 4.0 and lower, a --save flag is required.
```

## Import AEffect to your effect script
**JavaScript**
```JavaScript
let AEffect = require('aeffect');
```
**TypeScript**
```TypeScript
import AEffect from 'aeffect';
```

## Load subtitle files
**JavaScript**
```JavaScript
let AE = new AEffect();
AE.loadFromFile('path_to_subtitle_file'); // Load subtitle from file;
AE.loadFromText('subtitle strings'); // Load subtitle from string. Notice: Do not load twice or the later operation will override the previous one.
```