## Installing Locally For Development

1. Clone the repo
1. `cd mainsail-ui`
1. `yarn install`

## Developing 🔨

When working on Mainsail, you can run Storybook locally:
#### Requirements

- Node 12+

#### Run Storybook

```
yarn storybook
```

### Scaffold Your Files 🎉

When developing components, it can be time-consuming and cumbersome to try to mimic current project conventions.

We have taken the guesswork out of this and included built-in generators to help you scaffold the proper related component files in their respective locations. This eliminates boilerplate grunt work.

Behind the scenes this uses the fantastic [Plopjs](https://plopjs.com/).

To generate boilerplate and work on a new component:

```
yarn scaffold component
```

This will prompt you to answer some questions and generate the necessary working files for you.

The structure will look like this:

```src
├─ assets
├─ components
|  ├─ Button
|  |  ├─ Button.js
|  |  ├─ Button.scss
|  |  ├─ Button.stories.js
|  |  ├─ Button.test.js
|  |  └─ index.js
```
___