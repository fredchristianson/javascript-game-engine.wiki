_This is still being worked on._

The module folder structure has 2 layers
```
/modules
|   assert.js
|   dom.js
...
|   logging.js
|   timer.js
|   window.js
+---assertion
|       assert.js
|       ensure.js
+---dom
|       dom-common.js
|       dom.js
|       html.js
...
+---logging
|       api-writer.js
|       console-writer.js
|       log-formatter.js
|       log-level.js
|       log-message.js
|       log-output.js
|       logger.js
|       window-writer.js
...
```
JavaScript files directly under /modules are module interfaces (e.g. /modules/logging.js). Items exported from them should not change (often). In most cases, they have a subfolder with the same name that contains the implementation.  Implementation modules may change often but the interface will attempt to make the changes backward compatible.

Implementation modules may be imported but doing so creates a dependency that may break in the future.

All interface and implementation modules have an export at the end of the file.  These are the exports that are expected to be used and are the safest to import.  Even in implementation modules, there will be an attempt to keep them backward compatible.
Other items may be exported and can be imported but no they are likely to change.  

Many modules export a namespace rather than (or in addition to) individual items.  For example, the string module ends with
```
export function isEmpty(value) {
  return (
    STRING.isNull(value) || typeof value != 'string' || value.length == 0
  );
}

const STRING = {
  isNull,
  isEmpty,
  isNotEmpty,
  isString,
  isEqualNoCase,
  startsWithNoCase,
  toString,
  htmlElementToString
};

export { STRING };
```

The isEmpty function may be imported directly.  The preferred way to use it is
```
import {STRING} from '../modules/helpers/string.js';
if (STRING.isEmpty('')) {...}
```

There are no default exports.  All imports should be by named item.

Any items beginning with and underscore (_) are intended to only be used internally (by the class or implementation).  Using them is heavily discouraged.  If they are needed, another function should be created to access them.