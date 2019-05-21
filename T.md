## TPack-Utils
TPack-Utils 提供了大量 Node.js 开发必备的底层工具函数（下文有详细列表）。

一个 TPack-Utils 组件顶 111+ 个 NPM 上的现成组件。

### 为什么要重做轮子
NPM 是由社区共同维护的，相对稳定，但因此也使得各个组件的风格、命名不一。
1. 如果要掌握如此多的 NPM 组件，学习和记忆成本不可忽略，找起来也非常麻烦。
2. 存在大量重复的代码。以通配符为例，NPM 上的人气较高的通配符组件共 3 个，而不同的组件依赖了不同的通配符底层，使得用户重复依赖了多套通配符实现。
3. NPM 组件为了照顾所有人的使用习惯，往往提供了多种配置和参数校验，大幅降级了性能。
4. 很多 NPM 组件对中日韩文支持不好。

TPack-Utils 的组件则相对统一：
1. 以解决问题为目标，如果一个问题有多种解决方案，组件只保留一种性价比最高的方案，牺牲部分用户的习惯。
2. 提升性能、无冗余依赖。
3. 统一的全中文文档，VSCode 下可智能提示。

### 组件列表

#### `ansi` 模块

npm 组件名                   | TPack-Utils 对应的组件函数
----------------------------|----------------------------------------
`ansi-color`                | `color`
`ansi-colors`               | `color`
`kleur`                     | `bold`, `color`, `backgroundColor`
`ansi-style-codes`          | `ANSIColor`
`ansi-regex`                | `ansiCodeRegExp`
`strip-ansi`                | `removeANSICodes`
`strip-color`               | `removeANSICodes`
`ansi-stripper`             | `removeANSICodes`
`cli-truncate`              | `truncateString`
`ansi-color-table`          | `formatTable`
`chunk-text`                | `splitString`
-                           | `formatList`
`console-log-tree`          | `formatTree`
`formatter-codeframe`       | `formatCodeFrame`
`ansicolor`                 | `ansiToHTML`
`ansi-to-html`              | `ansiToHTML`
`ansi-html`                 | `ansiToHTML`
`stream-ansi2html`          | `ansiToHTML`
`ansi-color-table`          | `formatTable`
`string-width`              | `getStringWidth`
`monospace-char-width`      | `getCharWidth`

#### `asyncQueue` 模块

npm 组件名                   | TPack-Utils 对应的组件函数
----------------------------|----------------------------------------
`asyncqueue`                | `AsyncQueue`
`node-asyncqueue`           | `AsyncQueue`

#### `base64` 模块

npm 组件名                   | TPack-Utils 对应的组件函数
----------------------------|----------------------------------------
`js-base64`                 | `encodeBase64`, `decodeBase64`
`data-urlse`                | `encodeDataURI`, `decodeDataURI`

#### `commandLine` 模块

npm 组件名                   | TPack-Utils 对应的组件函数
----------------------------|----------------------------------------
`show-terminal-cursor`      | `showCursor`
`hide-terminal-cursor`      | `hideCursor`
`restore-cursor`            | `showCursor`
`clear-cli`                 | `clear`
`node-console-input`        | `input`
-                           | `select`

#### `crypto` 模块

npm 组件名                   | TPack-Utils 对应的组件函数
----------------------------|----------------------------------------
`md5`                       | `md5`
`sha1`                      | `sha1`

#### `deferred` 模块

npm 组件名                   | TPack-Utils 对应的组件函数
----------------------------|----------------------------------------
`deferred`                  | `Deferred`

#### `esm` 模块

npm 组件名                   | TPack-Utils 对应的组件函数
----------------------------|----------------------------------------
`esm`                       | `transformESModuleToCommonJS`

#### `esm` 模块

npm 组件名                   | TPack-Utils 对应的组件函数
----------------------------|----------------------------------------
`events`                    | `EventEmitter`
`tappable`                  | `EventEmitter`

#### `fileSystem` 模块

npm 组件名                   | TPack-Utils 对应的组件函数
----------------------------|----------------------------------------
`graceful-fs`               | `FileSystem`
`fs-extra`                  | `FileSystem`
`graceful-fs-extra`         | `FileSystem`
`mkdirp`                    | `FileSystem.createDir`
`make-dir`                  | `FileSystem.createDir`
`copy-files-tree`           | `FileSystem.copyDir`
`clean-dir`                 | `FileSystem.cleanDir`
`delete`                    | `FileSystem.deleteDir`
`del`                       | `FileSystem.deleteDir`
`rimraf`                    | `FileSystem.deleteDir`, `FileSystem.deleteFile`
`node-glob`                 | `FileSystem.glob`
`globby`                    | `FileSystem.glob`
`glob-all`                  | `FileSystem.glob`
`walker`                    | `FileSystem.walk`
`walkdir`                   | `FileSystem.walk`
`path-exists`               | `FileSystem.existsFile`, `FileSystem.existsDir`

#### `html` 模块

npm 组件名                   | TPack-Utils 对应的组件函数
----------------------------|----------------------------------------
`ent`                       | `encodeHTML`, `decodeHTML`
`entities`                  | `encodeHTML`, `decodeHTML`
`html-entities`             | `encodeHTML`
`decode-html`               | `decodeHTML`
`html-decoder`              | `decodeHTML`
`html-entity-decoder`       | `decodeHTML`
`html-encoder-decoder`      | `encodeHTML`, `decodeHTML`
-                           | `quoteHTMLAttribute`
-                           | `quoteHTMLAttribute`, `unquoteHTMLAttribute`
`html-parser`               | `parseHTML`

#### `lineColumn` 模块

npm 组件名                   | TPack-Utils 对应的组件函数
----------------------------|----------------------------------------
`lines-and-columns`         | `indexToLineColumn`, `lineColumnToIndex`
`find-line-column`          | `indexToLineColumn`, `lineColumnToIndex`
-                           | `buildIndexCache`

#### `matcher` 模块

npm 组件名                   | TPack-Utils 对应的组件函数
----------------------------|----------------------------------------
`glob`                      | `Matcher`
`node-glob`                 | `Matcher`
`minimatch`                 | `match`
`macromatch`                | `match`
`anymatch`                  | `match`
`glob-base`                 | `Matcher.base`
`glob-parent`               | `Matcher.base`

#### `misc` 模块

npm 组件名                   | TPack-Utils 对应的组件函数
----------------------------|----------------------------------------
`strip-bom`                 | `stripBOM`
`sorted-array-type`         | `insertSorted`
`throttle-debounce`         | `throttle`
`escape-string-regexp`      | `escapeRegExp`
`object-to-map`             | `objectToMap`
`format-date`               | `formatDate`
`pretty-hrtime`             | `formatHRTime`
`pretty-time`               | `formatHRTime`
`pretty-size`               | `formatSize`

#### `path` 模块

npm 组件名                   | TPack-Utils 对应的组件函数
----------------------------|----------------------------------------
`rename-extension`          | `setExt`
`changefilesname`           | `setName`
`is-relative`               | `isAbsolutePath`
`is-absolute`               | `isAbsolutePath`
`normalize-path`            | `normalizePath`
`path-is-inside`            | `containsPath`
`contains-path`             | `containsPath`

#### `require` 模块

npm 组件名                   | TPack-Utils 对应的组件函数
----------------------------|----------------------------------------
`resolve-from`              | `resolve`

#### `process` 模块

npm 组件名                   | TPack-Utils 对应的组件函数
----------------------------|----------------------------------------
`cross-spawn`               | `exec`
`execa`                     | `exec`
`open`                      | `open`
`signal-exit`               | `onExit`, `offExit`

#### `server` 模块

npm 组件名                   | TPack-Utils 对应的组件函数
----------------------------|----------------------------------------
`express`                   | `HTTPServer`
`koa`                       | `HTTPServer`
`body-parser`               | `HTTPRequest.body`
`cookie-parser`             | `HTTPRequest.cookie`

#### `sourceMap` 模块

npm 组件名                   | TPack-Utils 对应的组件函数
----------------------------|----------------------------------------
`source-map`                | `SourceMapBuilder`
`convert-source-map`        | `SourceMapBuilder`
`merge-source-map`          | `SourceMapBuilder.applySourceMap`

#### `textDocument` 模块

npm 组件名                   | TPack-Utils 对应的组件函数
----------------------------|----------------------------------------
`magic-string`              | `TextDocument`

#### `textWriter` 模块

npm 组件名                   | TPack-Utils 对应的组件函数
----------------------------|----------------------------------------
`string-builder`            | `TextWriter`
`source-list-map`           | `SourceMapTextWriter`
`fast-sourcemap-concat`     | `SourceMapTextWriter`

#### `url` 模块

npm 组件名                   | TPack-Utils 对应的组件函数
----------------------------|----------------------------------------
`resolve-pathname`          | `resolveURL`
`relative-url`              | `relativeURL`
`is-relative-url`           | `isAbsoluteURL`

#### `watcher` 模块

npm 组件名                   | TPack-Utils 对应的组件函数
----------------------------|----------------------------------------
`chokidar`                  | `FileSystemWatcher`
`gaze`                      | `FileSystemWatcher`
`sane`                      | `FileSystemWatcher`
`watchpack`                 | `FileSystemWatcher`