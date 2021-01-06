## Contributing Guideline

This guide is intended for JavaScript developers who are interested in contributing to the Canadian Geospatial Platform Viewer code base. You should be comfortable with the source control tool named Git, have an account on [GitHub](https://github.com), and possess some basic experience with npm and node.

### Tools
Below is a list of the software you'll need to download and install before continuing:

* A source code editor. We use [Visual Studio Code](https://code.visualstudio.com/) with these extension (Prettier, ESLint and Better Comment), but feel free to use one you're most comfortable with.
* [Git](https://git-scm.com/downloads)
>A version control system (VCS) for tracking changes in computer files and coordinating work on those files among multiple people.
* [Node.js](https://nodejs.org/en/) v12.13.0+ supported, v15.5.1 current
>Node.js® is a JavaScript runtime built on Chrome's V8 JavaScript engine. Node.js uses an event-driven, non-blocking I/O model that makes it lightweight and efficient. Node.js' package ecosystem, npm, is the largest ecosystem of open source libraries in the world.

### Commits
Commit message format
Each commit message consists of a header and a footer. The header has a special format that includes a type, scope and subject:
```
<type>(<scope>): <subject>
<footer>
```
Any line of the commit message cannot be longer 100 characters. This allows the message to be easier to read on github as well as in various git tools.

__Type__
Must be one of the following:

* __feat__: A new feature
* __fix__: A bug fix
* __docs__: Documentation only changes
* __style__: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
* __refactor__: A code change that neither fixes a bug or adds a feature
* __perf__: A code change that improves performance
* __test__: Adding missing tests
* __chore__: Changes to the build process or auxiliary tools and libraries such as documentation generation

__Scope__
The scope could be anything specifying place of the commit change. For example UI, geoSearch, plugin, API, etc...

__Subject__
The subject contains succinct description of the change.

__Footer__
The footer is the place to reference GitHub issues that this commit Closes (e.g. Closes #11).