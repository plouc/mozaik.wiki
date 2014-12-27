# Widgets



## Jenkins

### Jenkins job builds histogram

Show jenkins job builds histogram

![jenkins job builds histogram screenshot](https://raw.githubusercontent.com/wiki/plouc/mozaik/assets/jenkins.job_builds_histogram.png)

```javascript
  dashboards: [
    {
      //…
      widgets: [
        {
          type: 'jenkins.job_build_histogram', job: 'my-job',
          columns: 1, rows: 1, x: 0, y: 0
        },
      ]
    }
  ]
```

#### parameters

key     | description
--------|-------------------------
**job** | jenkins job identifier



## Github

### User badge

Show github user badge

```javascript
  dashboards: [
    {
      //…
      widgets: [
        {
          type: 'github.user_badge', user: 'plouc',
          columns: 1, rows: 1, x: 0, y: 0
        },
      ]
    }
  ]
```

#### parameters

key       | description
----------|-------------------------
**plouc** | github user identifier



## Travis

## AWS