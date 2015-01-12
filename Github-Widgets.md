## Github User badge

> Show github user badge.

![github user badge](https://raw.githubusercontent.com/wiki/plouc/mozaik/assets/github.user_badge.png)

### parameters

key    | required | description
-------|----------|--------------------------
`user` | yes      | *github user identifier*

### usage

```javascript
{
  type: 'github.user_badge', user: 'plouc',
  columns: 1, rows: 1, x: 0, y: 0
}
```



## Github Repository Contributors Stats

> Show github contributors stats.

![github repotory contributors stats](https://raw.githubusercontent.com/wiki/plouc/mozaik/assets/github.repository_contributors_stats.png)

### parameters

key          | required | description
-------------|----------|---------------
`repository` | yes      | *github repository*

### usage

```javascript
{
  type: 'github.repository_contributors_stats', repository: 'plouc/mozaik',
  columns: 1, rows: 1, x: 0, y: 0
}
```