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
 +——————+——————+——————+
 |             |      |
 |             |      |
 +——————+——————+——————+  rows: 2
 |      |             |
 |      |             |
 +——————+——————+——————+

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