To aid in consistency and accuracy, Mainsail-UI utilizes [eslint](https://eslint.org/) and [prettier](https://prettier.io/).

To get the most out of these, we (strongly) **recommend** you use an editor that supports their usage via plugins. This will allow you to format on save and see realtime feedback about what may possibly be wrong with your code.

For example, boolean prop type naming is enforced by eslint. 

![boolean prop linting](https://user-images.githubusercontent.com/30707961/107783174-f5c5fa00-6d17-11eb-9866-b51a9c5105bc.png)

## Setup for VS Code <img src="https://user-images.githubusercontent.com/30707961/107785711-ed22f300-6d1a-11eb-8c7f-c78bde3d014d.png" width="30" />

Once you run `yarn install` on the project, you should have the necessary linters and plugins for the project **but** you will still need to install the editor plugin to enable operation during editing.


### Install the Editor Plugins

- [ESlint Plugin](https://github.com/Microsoft/vscode-eslint): recommended for linting VS Code.
- [Prettier Plugin](https://github.com/prettier/prettier-vscode): recommended for _format on save_ functionality.

Once installed (an app restart may be necessary), you should see linting take place inline and this can also be confirmed by opening your terminal with <kbd>ctrl</kbd> + <kbd>~</kbd> and you should see the **PROBLEMS** tab display output (if there's an actual issue). You can test this by naming a prop wrong (see previous screen).

**Example**

![image](https://user-images.githubusercontent.com/30707961/107783977-e5fae580-6d18-11eb-9894-fff68d201db4.png)

## Troubleshooting 🚨

### I got nothing going on

**Did you install the plugin for VS Code?**

If you have any issues seeing linting support during your editor workflow, check the **OUTPUT** tab in the VS Coded Terminal as it will usually display any conflicts and issues that arise.

![image](https://user-images.githubusercontent.com/30707961/107784396-64f01e00-6d19-11eb-8e01-c08c4bb4e6a5.png)

**Is the installed (and enabled plugin) set to run `onType` or `onSave`?**

![image](https://user-images.githubusercontent.com/30707961/107784962-07100600-6d1a-11eb-913f-d19dbed18586.png)

