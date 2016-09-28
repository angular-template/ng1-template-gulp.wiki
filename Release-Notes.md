## Installation
```sh
npm uninstall --save-dev ng1-template-gulp
npm install --save-dev ng1-template-gulp
```

## 1.1.0
This version enforces the `noImplicitAny` Typescript build option to disallow implicit use of the `any` data type. The explicit use of `any` is already forbidden by the TSLint rules.

### Impact
**This is a potentially breaking change.** If you are using code that implicitly uses the `any` type, this update will cause the Typescript build to fail. To fix, you will need to correct all the Typescript compiler errors.

To ease the transition, we are temporarily allowing you to disable the implicit `any` checks while you fix the errors.
To disable the checks, add the following two lines to your `gulp.config.ts` file:

```javascript
config.options.typescriptBuild.noImplicitAny = false;
config.options.typescriptVet.noImplicitAny = false;
```

In a future update, we will be removing the ability to disable these checks.