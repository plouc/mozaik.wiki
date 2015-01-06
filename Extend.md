# Extend

You can easily add your own widgets to mozaïk.

## Anatomy of an extension

```bash
  |
  +——+ src/
     |
     +——+ ext/
        |
        +——+ my-extension/ # your extension root directory
           |
           +——+ components/ # React components
           |  |
           |  +——— MyComponent.jsx
           |  +——— register.js # expose your components
           |
           +——+ __tests__/ # React components tests (jest)
           |  |
           |  +——— MyComponent-test.js
           |
           +——+ scss/ # custom styles (sass)
           |  |
           |  +——— _my-component.scss
           |  +——— index.scss # sass entry point
           |
           +——— client.js # server side javascript (used to fetch data)
```

Note that you do not have to manually import your extension to make it available:

* the `collect:js` gulp task imports the **react components** defined in `my-extension/components/register.js`
  in `src/collectedComponents`.
* the `collect:styk` gulp task will take care of your **custom styles**, all you have to do is provide an `index.styl`
  which wil be automatically imported in `src/collected.styl`.
* the `client.js` file should export a simple javascript object with each available operation returning a **promise**.

Because all existing widgets are build in this way, you should have a look at them.
