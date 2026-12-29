# Medium article examples

> **Support has ended.** This archive preserves the examples from [Santiago Molina’s Medium articles](https://medium.com/@santi020k). There will be no further updates, bug fixes, or security patches. Keep these examples local and use them for study only.

## Find an example

`main` contains the final maintenance update (v0.2.0). To follow an article with its original dependencies and configuration, browse the corresponding snapshot on GitHub.

[Post 1](https://github.com/santi020k/medium-posts/tree/post-1) · [Post 2](https://github.com/santi020k/medium-posts/tree/post-2) · [Post 3](https://github.com/santi020k/medium-posts/tree/post-3) · [Post 4](https://github.com/santi020k/medium-posts/tree/post-4)

Each component folder includes its implementation, Vitest tests, and Storybook stories.

| Example | What to explore |
| --- | --- |
| [Button](src/components/atoms/button) | Compare button styles and sizes. |
| [Badge](src/components/atoms/badge) | See how a small component handles different props. |
| [GroupButtons](src/components/molecules/group-buttons) | Follow how individual buttons compose into a group. |

The [Storybook configuration](config/.storybook), [test setup](config/tests), and [Git hooks](config/.husky) show how the tools fit together.

## Run locally

Use Node.js 22.22.2 or a later 22.x release and npm. The Storybook scripts use POSIX shell syntax. Run `npm ci` from the repository root to install the locked dependencies. The Next.js build fetches Inter from Google Fonts.

| Command | Result |
| --- | --- |
| `npm run dev` | Opens the Next.js development server at [localhost:3000](http://localhost:3000). |
| `npm run storybook` | Serves the component stories at [localhost:6006](http://localhost:6006). |
| `npm test` | Watches for changes and reruns affected tests. |
| `npm run verify` | Runs lint, type checking, all tests once, and both production builds. |

For more writing, visit [santi020k.com](https://santi020k.com/blog). The [ESLint configuration](https://github.com/santi020k/eslint-config-basic) lives in a separate repository.
