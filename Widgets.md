# Widgets

## Jenkins

### Jenkins job builds histogram

Show jenkins job builds histogram

```javascript
  dashboards: [
    {
      //…
      widgets: [
        {
          type: 'jenkins.job_build_histogram',
          job:  'my-job',
          columns: 1, rows: 1,
          x: 2, y: 1
        },
      ]
    }
  ]

```

## Github

## Travis

## AWS