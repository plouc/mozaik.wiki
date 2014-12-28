# Widgets

* [Jenkins](https://github.com/plouc/mozaik/wiki/widgets#jenkins)
* [Github](https://github.com/plouc/mozaik/wiki/widgets#github)
* [Travis](https://github.com/plouc/mozaik/wiki/widgets#travis)
* [AWS](https://github.com/plouc/mozaik/wiki/widgets#aws)
* [Sensu](https://github.com/plouc/mozaik/wiki/widgets#sensu)



## Jenkins

### Jenkins job builds histogram

> Show jenkins job builds histogram.

![jenkins job builds histogram screenshot](https://raw.githubusercontent.com/wiki/plouc/mozaik/assets/jenkins.job_builds_histogram.png)

#### parameters

key   | description
------|--------------------------
`job` | *jenkins job identifier*

#### usage

```javascript
{
  type: 'jenkins.job_build_histogram', job: 'my-job',
  columns: 1, rows: 1, x: 0, y: 0
}
```



## Github

### User badge

> Show github user badge.

#### parameters

key     | description
--------|--------------------------
`plouc` | *github user identifier*

#### usage

```javascript
{
  type: 'github.user_badge', user: 'plouc',
  columns: 1, rows: 1, x: 0, y: 0
}
```



## Travis



## AWS



## Sensu

### Events

> Display sensu current events.

#### parameters

*This widget has no parameter*

### usage

```javascript
{
  type: 'sensu.events',
  columns: 1, rows: 1, x: 0, y: 0
}
```