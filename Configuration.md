# Configuration

Mozaïk can be configured through a simple js confi file `config.js` located at the root folder

```javascript
module.exports = {
  dashboards: [
    {
      columns: 3,
      rows:    2
    }
  ]
};
```

## Grid system

Mozaïk provide a simple way to define dashboard layout


To configure a layout like this:

```
                columns: 3
 +——————————————+——————————————+——————————————+
 |              |                             |
 |  x: 0  y: 0  |         x: 1  y: 0          |
 |  columns: 1  |         columns: 2          |
 |  rows:    1  |         rows:    1          |
 |              |                             |
 +——————————————+——————————————+——————————————+ rows: 2
 |                             |              |
 |         x: 0  y: 1          |  x: 2  y: 1  |
 |         columns: 2          |  columns: 1  |
 |         rows:    1          |  rows:    1  |
 |                             |              |
 +——————————————+——————————————+——————————————+

```

Define layout columns/rows:

```javascript`
  dashboards: [
    {
      columns: 3,
      rows:    2
    }
  ]
``