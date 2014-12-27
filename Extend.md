# Extend

You can easily add your own widgets to mozaïk.

Create your extension structure :

```
  |
  +——+- src
     |
     +——+- ext
        |
        +——+- my-extension // your extension root directory
           |
           +——+- components // React components
           |  |
           |  +——— MyComponent.jsx
           |  +——— register.js
           |
           +——+- scss // custom styles (sass)
           |  |
           |  +——— _my-component.scss
           |  +——— index.scss
           |
           +——— client.js // server side javascript (used to fetch data)

```