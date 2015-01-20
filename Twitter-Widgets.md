## Twitter Client Configuration

In order to use the Mozaïk twitter widgets, you **must** configure its **client**.

### parameters

key              | description
-----------------|-------------------------
`consumerKey`    | *twitter consumer key*
`consumerSecret` | *twitter consumer secret*
`accessTokenKey` | *twitter access token key*
`accessTokenKey` | *twitter access token key*

### usage

```javascript
{
  //…
  api: {
    twitter: {
      consumerKey:       'xxxxx',
      consumerSecret:    'xxxxx',
      accessTokenKey:    'xxxxx',
      accessTokenSecret: 'xxxxx'
    }
  }
}
```