# Jenkins Widgets



## Jenkins — client

### parameters

key             | description
----------------|-------------------------
`baseUrl`       | *jenkins base url*
`auth.user`     | *jenkins auth user*
`auth.password` | *jenkins auth password*

### usage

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



## Jenkins — job builds histogram

> Show jenkins job builds histogram.

![jenkins job builds histogram](https://raw.githubusercontent.com/wiki/plouc/mozaik/assets/jenkins.job_builds_histogram.png)

### parameters

key   | description
------|--------------------------
`job` | *jenkins job identifier*

### usage

```javascript
{
  type: 'jenkins.job_build_histogram', job: 'my-job',
  columns: 1, rows: 1, x: 0, y: 0
}
```



## Jenkins — job status

> Display job current build status.

### parameters

key   | description
------|--------------------------
`job` | *jenkins job identifier*

### usage

```javascript
{
  type: 'jenkins.job_status', job: 'my-job',
  columns: 1, rows: 1, x: 0, y: 0
}
```
