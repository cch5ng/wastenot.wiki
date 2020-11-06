## missing

feedback on successful mappings saved


## bad mappings

half and half => ham, corned Beef (bagged and sealed)

pastrami (no match)

turkey (ground turkey)

bread (no match)

green cabbage (no match)

hot dogs => hot dogs (opened)


------

## removed from expiration dict

```
  'eggs (cracked yolks, whites)': {
    refrigerator: '2 - 4 days',
    refrigeratorInt: 172800000,
    freezer: '1 year',
    keyWords: [ 'egg whites', 'egg yolks' ],
    category: 'protein'
  },
  'eggs (hard-boiled)': {
    refrigerator: '1 week',
    refrigeratorInt: 604800000,
    freezer: null,
    keyWords: [ 'hard-boiled eggs', 'hard-cooked eggs', 'hard boiled eggs' ],
    category: 'protein'
  },

```


------

## archive

removed from tsconfig.json

either could not get css modules configured properly or might have been testing changes on the wrong component/view

```
"plugins": [
      { "name": "typescript-plugin-css-modules",
        "options": {
          "classnameTransform": "camelCase"
        }        
      }
    ],

 "include": [
    "src"
  ],
```