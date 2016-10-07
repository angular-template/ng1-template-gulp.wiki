# Installation
To install the latest version
```sh
npm uninstall --save-dev ng1-template-gulp
npm install --save-dev ng1-template-gulp
```

To install a specific version (example: 1.4.0)
```sh
npm uninstall --save-dev ng1-template-gulp
npm install --save-dev ng1-template-gulp@1.4.0
```

Verify the correct version of the package is installed by running the following command:
```sh
npm list ng1-template-gulp
```

# 1.4.0
This release adds several features and fixes, and includes breaking changes. Please see the impact of each change to understand what breaks.

> Note: This update needs to be used in conjunction with the [1.1.0 update](https://github.com/angular-template/ng1-template-core/wiki/Release-Notes#110) of the ng1-template-core Bower package.

## Changes in UI concepts
There are several changes to the default UI conventions used by the template.

### Routed components (breaking)
Components with routes are now called pages and should be decorated with the new `@Page` decorator instead of `@Component`. The `@Page` decorator has the exact same parameters as `@Component`, so you just need to change the decorator name and leave everything else as-is.

```typescript
@Component({
    selector: 'dashboard'
}, {
    path: '/dashboard',
    parent: common.layouts.main.name
})
```

is replaced by:

```typescript
@Page({
    selector: 'dashboard'
}, {
    path: '/dashboard',
    parent: common.layouts.main.name
})
```

#### Impact on existing code
*This is a breaking change.* You will need to change to the `@Page` decorator for all your components with routes.

### Non-routed components
Components without routes will continue to use the `@Component` decorator.

### Master layouts
In previous versions, layouts could be nested under other layouts, but to do this would require some configuration changes to ensure that the parent layout code was executed before the child layout.

This update adds convention to allow for one level of layout nesting without changing the configuration. To do this, the Typescript file name for parent layouts should be suffixed with `.masterlayout` instead of just `.layout`.

### Layout file name conventions (potentially breaking)
This update enforces that all layouts (other than master layouts) should have their Typescript file names suffixed with `.layout`, in addition to the existing convention that they must be placed under a `<module name>/layouts/<layout name>` folder.

#### Impact on existing code
*Potentially breaking.* If you have layouts that do not have the `.layout` suffix, you will need to rename the file to have it or update the configuration to ignore the convention.

### Master pages
Just like with layouts, pages can be nested in each other to any level. However, this would require a configuration change to ensure that the parent page code is executed before the child page.

This update adds convention to allow for one level of page nesting without changing the configuration. To do this, the Typescript file name for the parent pages should be suffixed with `.masterpage`.

## Static file configuration for misc files
In the `gulp.config.ts` file, the `staticFiles` property has a new field that allows copying of any type of file and includes support for file name transformations before copying.

```typescript
// Copies all text files from assets/data to <output>/data, but excludes
// any files whose names start with '_'.
config.staticFiles.files['text-files'] = (rootFolder: string) => ({
    src: `${config.folders.assets}data/**/*.txt`,
    dest: `${rootFolder}data/`,
    transformFileName: (fn: string) => fn[0] === '_' ? undefined : fn;
});
```

### Impact on existing code
None

## Improved TSLint output
This update improves the TSLint output by using the `tslint-stylish` reporter instead of the `verbose` one.

# 1.3.0
This release adds support for placing image files in module folders. These images could be specific to the entire module or a feature in the module, so placing it under the module folder will make more sense than in the `assets/images` folder.

Images placed under a module's folder will be copied under the `images/<module name>` folder in the same structure. For example:

|Source image location|Output location|
|---------------------|---------------|
|`client/modules/<module name>/`|`images/<module name>/`|
|`client/modules/<module name>/images`|`images/<module name>/images`|
|`client/modules/common/dashboard/`|`images/common/dashboard`|

A new configuration preference has been added to enable or disable this feature.

```typescript
config.preferences.addModuleImagesToStaticFiles = true;
```

The feature is enabled by default.

## Impact
If you are already using images under module folders and have a custom configuration to handle them, then this setting will cause side effects. You will need to adjust your setting or disable this feature by setting the `addModuleImagesToStaticFiles` preference to false.

# 1.2.0

## Typescript compiler `noImplicitAny` option enabled by default
The `noImplicitAny` option of the Typescript compiler includes additional checks to prevent the implicit usage of the `any` type. While the default TSLint rules prevent explicit usage of the `any` type, there is no option to flag the implicit use of the type.

There are a few areas in Typescript where the implicit usage of `any` is valid, so an additional compiler option `suppressImplicitAnyIndexErrors` is also enabled by default, which causes these exceptional usages to be allowed.

While this may seem like a more restrictive change, the intention is to actually reduce the amount of typing done by developers by enabling support for type inference. Currently, the TSLint rules enforce that types must be specific everywhere, even in places where the compiler can infer the type. In a future update, we will disable the option, but still prevent usage of `any` by enabling `noImplicitAny` by default.
This will remove the need for code like this:
```typescript
let productName: string = 'Angular';
```

and allow this instead:
```typescript
let productName = 'Angular';
```

### Impact
**This is a potentially breaking change.** If you are using code that implicitly uses the `any` type, this update will cause the Typescript build to fail. To fix, you will need to correct all the Typescript compiler errors.

To ease the transition, we are temporarily allowing you to disable the implicit `any` checks while you fix the errors.
To disable the checks, add the following line to your `gulp.config.ts` file:

```javascript
config.options.typescriptBuild.noImplicitAny = false;
```

In a future update, we will be removing the ability to disable these checks.

## Self-contained builds
The ng1-template-gulp package now adds all the necessary dependencies to run as a self-contained package without installing the global dependencies - *Bower*, *Gulp* and *Typings*.
This was added to support scenarios on continuous integration (CI)/build servers, where it might be an issue to install global dependencies due to permission issues or version conflicts.

Note: The self-contained build is more restrictive and is only targetted at CI/build servers. For developer machines, it is still recommended to install the global dependencies to get access to all features of the template.

### Self-contained builds for Node 4.x
Due to the way Node 4.x installs packages, you will need to install some additional dev dependencies if your project is using Node 4.x anywhere in the developer machines or the CI/build server.

```sh
npm install --save-dev bower typings @types/node
```

If you are using Node 5.x or higher, then this step is not required.

### Other changes required
If you are planning ti support a self-contained build, the following changes are also required to the project:

#### Add custom scripts to the package.json file
Add the following scripts section into your package.json file, overriding any duplicate commands:
```json
  "scripts": {
    "postinstall": "bower install && typings install",
    "start": "gulp serve",
    "build": "gulp build",
    "build-dist": "gulp build-dist --env=prod",
    "clean": "gulp clean",
    "code": "gulp code",
    "compile": "gulp compile",
    "lint": "gulp lint",
    "serve-dist": "gulp serve-dist",
    "vet": "gulp vet"
  }
```

#### Update the `.pre-commit` file
If are using Git for version control and are using the `.pre-commit` file in the root folder to run vet checks before commits, change the contents of the file to:
```sh
npm run vet --fail-on-error=1
```

### Update script on CI/build server
Currently, you will be using some form of the `gulp build-dist` command to create a production build on the CI/build server.

Instead, you must now use the following command:
```sh
npm run build-dist
```

If you want to customize the command being run (for example, to use the `--env=prod` option), you'll have to update the `build-dist` script value in package.json.
