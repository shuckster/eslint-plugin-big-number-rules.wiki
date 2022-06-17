# `big-number-rules` 🔢 docs

```sh
$ pnpm i eslint-plugin-big-number-rules --save-dev
```

- [Installation + Configuration](https://github.com/shuckster/eslint-plugin-big-number-rules/wiki#installation)

## Automatically using settings

The plugin supports `importDeclaration` and `importSpecifier` options.

If set, rules will only apply to files with the desired `import`, and optionally, the specifier too.

For example:

```json
// .eslintrc
{
  "plugins": ["big-number-rules"],
  "settings": {
    "big-number-rules": {
      // Specify the following if you want rules to
      // apply only to files with this declaration:
      //
      //   import ... from 'bignumber.js'
      //
      "importDeclaration": "bignumber.js",

      // Optionally, you can also apply rules only when
      // importing the desired specifier from such
      // declarations:
      //
      //   import BigNumber from 'bignumber.js'
      //
      "importSpecifier": "BigNumber"
    }
  }
}
```

Now, rules will only be applied to files that have the following import:

```js
// sum.js
import BigNumber from 'bignumber.js'

const sum = 1 + 2
//          ^^^^^ - Is this a financial calculation?
//                  (big-number-rules/arithmetic)

...
```

```json
// .eslintrc
{
  "plugins": ["big-number-rules"],
  "settings": {
    "big-number-rules": {
      "importDeclaration": "bignumber.js",
      "importSpecifier": "BigNumber"
    }
  }
}
```

For now this is ESM only, so it won't work with `require()` I'm afraid.

## Manual strategies

By default, `importDeclaration` and `importSpecifier` are both set to `"__IGNORE__"`, meaning all files that eslint is interested in will be processed.

Leaving this default in place on a large project will likely result in looooads of warnings. It's not like we use `===` just for arithmetic, right? :)

There are a few strategies we can employ to keep the number of warnings down to something useful:

1. Read all of the warnings and address the ones that need addressing

2. Add line-by-line and file-by-file ignore comments

3. Centralise your calculations into a few files only

Taken in-order I think these constitute a good approach to ending up with a finance-safe codebase: Identify what needs fixing, fix them, and refactor the calculations as you go into more centralised places. You can also use a combination of `importDeclaration`/`importSpecifier` and eslint's rule-enabling comment syntax to do things file-by-file.

### TypeScript

If you use TypeScript and would like to enforce a limited API wrapper around `bignumber.js`, you can try out the following:

Make a wrapper:

```ts
// large-number.ts

// eslint-disable-next-line
import BigNumber from 'bignumber.js';

export class LargeNumber {
  // Enforce typings...
  sum(...numbers: BigNumber[]) {
    return BigNumber.sum(...numbers);
  }
  // etc...
}
```

Enforce its use:

```json
// .eslintrc
{
  "settings": {
    "big-number-rules": {
      "importDeclaration": "~/large-number.js",
      "importSpecifier": "LargeNumber",
      "construct": "LargeNumber"
    }
  },
  "rules": {
    "no-restricted-imports": [
      "error",
      {
        "paths": [
          {
            "name": "bignumber.js",
            "message": "Please use 'LargeNumber' instead of 'BigNumber'"
          }
        ]
      }
    ]
  }
}
```

```json
```