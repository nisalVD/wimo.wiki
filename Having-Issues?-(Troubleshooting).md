## Having Issues? (Troubleshooting)

- Make sure you ran all steps in Get started including the initial machine setup.
- Run yarn install - If you forget to do this, you'll see this: babel-node: command not found.
- Install the latest version of Node. Or install Node 5.12.0 if you're having issues on Windows. Node 6 has issues on some Windows machines.
- Make sure files with names that begin with a dot (.babelrc, .editorconfig, .eslintrc) are copied to the project directory root. This is easy to overlook if you copy this repository manually.
- Don't run the project from a symbolic link. It may cause issues with file watches.
- Delete any .eslintrc that you're storing in your user directory. Also, disable any ESLint plugin / custom rules that you've enabled within your editor. These will conflict with the ESLint rules defined in this project.
- Make sure you don't have NODE_ENV set to production on your machine. If you do then the development dependencies won't be installed. 