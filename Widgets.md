# Widgets

* [Jenkins](https://github.com/plouc/mozaik/wiki/widgets-jenkins)
* [Time](https://github.com/plouc/mozaik/wiki/widgets#time)
* [Github](https://github.com/plouc/mozaik/wiki/widgets-github)
* [Travis](https://github.com/plouc/mozaik/wiki/widgets-travis)
* [AWS](https://github.com/plouc/mozaik/wiki/widgets#aws)
* [Sensu](https://github.com/plouc/mozaik/wiki/widgets#sensu)



## Time

### Time — Clock

> Not really useful, but every dashboard composition tool must have one :)

![clock](https://raw.githubusercontent.com/wiki/plouc/mozaik/assets/time.clock.png)

#### parameters

*This widget has no parameter*

#### usage

```javascript
{
  type: 'time.clock',
  columns: 1, rows: 1, x: 0, y: 0
}
```



## AWS

*TODO*


## Sensu

### Sensu — Events

> Display sensu current events.

#### parameters

*This widget has no parameter*

#### usage

```javascript
{
  type: 'sensu.events',
  columns: 1, rows: 1, x: 0, y: 0
}
```
