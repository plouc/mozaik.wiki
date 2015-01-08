# Widgets

* [Jenkins](https://github.com/plouc/mozaik/wiki/widgets#jenkins)
* [Time](https://github.com/plouc/mozaik/wiki/widgets#time)
* [Github](https://github.com/plouc/mozaik/wiki/widgets#github)
* [Travis](https://github.com/plouc/mozaik/wiki/widgets#travis)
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



## Jenkins

### Jenkins — client


#### parameters

key             | description
----------------|-------------------------
`baseUrl`       | *jenkins base url*
`auth.user`     | *jenkins auth user*
`auth.password` | *jenkins auth password*

#### usage

```javascript
{
  //…
  api: {
    jenkins: {
      baseUrl: 'https://my-jenkins.ci',
      auth: {
        user:     'user',
        password: 'password'
      }
    }
  }
}
```

### Jenkins — job builds histogram

> Show jenkins job builds histogram.

![jenkins job builds histogram](https://raw.githubusercontent.com/wiki/plouc/mozaik/assets/jenkins.job_builds_histogram.png)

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

### Jenkins — job status

> Display job current build status.

#### parameters

key   | description
------|--------------------------
`job` | *jenkins job identifier*

#### usage

```javascript
{
  type: 'jenkins.job_status', job: 'my-job',
  columns: 1, rows: 1, x: 0, y: 0
}
```




## Github

### Github — User badge

> Show github user badge.

![github user badge](https://raw.githubusercontent.com/wiki/plouc/mozaik/assets/github.user_badge.png)

#### parameters

key    | description
-------|--------------------------
`user` | *github user identifier*

#### usage

```javascript
{
  type: 'github.user_badge', user: 'plouc',
  columns: 1, rows: 1, x: 0, y: 0
}
```

### Github — Repository Contributors Stats

> Show github contributors stats.

![github repotory contributors stats](https://raw.githubusercontent.com/wiki/plouc/mozaik/assets/github.repository_contributors_stats.png)

#### parameters

key          | description
-------------|--------------------------
`repository` | *github repository*

#### usage

```javascript
{
  type: 'github.repository_contributors_stats', repository: 'plouc/mozaik',
  columns: 1, rows: 1, x: 0, y: 0
}
```



## Travis

### Travis — Repository

![travis repository](https://raw.githubusercontent.com/wiki/plouc/mozaik/assets/travis.repository.png)

> Display travis repo infos

#### parameters

key          | description
-------------|--------------------------
`owner`      | *repo owner*
`repository` | *repo name*

#### usage

```javascript
{
  type: 'travis.repository',
  owner: 'plouc', repository: 'mozaik',
  columns: 1, rows: 1, x: 0, y: 0
}
```


### Travis — Build history

![travis build history](https://raw.githubusercontent.com/wiki/plouc/mozaik/assets/travis.build_history.png)

> Display travis repo build history

#### parameters

key          | description
-------------|--------------------------
`owner`      | *repo owner*
`repository` | *repo name*

#### usage

```javascript
{
  type: 'travis.build_history',
  owner: 'plouc', repository: 'mozaik',
  columns: 1, rows: 1, x: 0, y: 0
}
```

### Travis — Build histogram

![travis build histogram](https://raw.githubusercontent.com/wiki/plouc/mozaik/assets/travis.build_histogram.png)

> Display travis repo build histogram (duration / build number / status)

#### parameters

key          | description
-------------|--------------------------
`owner`      | *repo owner*
`repository` | *repo name*

#### usage

```javascript
{
  type: 'travis.build_histogram',
  owner: 'plouc', repository: 'mozaik',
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
