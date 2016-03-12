1. **Extensibility.** I imagine this will manifest itself as some sort of pipeline that almost all features will hook into. This will make it easier to add new features to the library and for users to easily implement their own behaviors without code changes. 

2. **Support for modern browsers only.** This includes Chrome, Firefox, Safari 9+, and IE11+. It's prudent to drop support for IE10 and older since Microsoft has dropped support for those browsers. By avoiding legacy browsers, we can rely more on the power of the modern web API and JavaScript. This will also make testing much easier.

3. **Focus on small self-contained modules** that are more easily testable and can be used outside of this project. Most likely these modules will be managed using ES6 modules.

4. **Less clutter and complexity surrounding the build system.** Instead of using grunt, or gulp, the plan is to keep the build _simple_ and rely on npm alone as much as possible. The build for Fine Uploader is horribly complex. By using Webpack and ES6 modules, perhaps we can make the next generation file uploader easier to organize and build.

5. **Removal of jQuery, but not ruling out other 3rd-party dependencies** as long as they are essential and focused. One of the goals of Fine Uploader was to avoid dependencies at all costs. I still believe it is _very_ important to be discerning about 3rd-party dependencies, but I don't want that to limit the library in any way or force us to unnecessarily reinvent the wheel. Any 3rd-party dependencies would likely be limited to use in plug-ins. I'd like to keep the core library dependency free, if possible.

6. **Maintain existing Fine Uploader feature set**, less any features that are not widely used or considered to be "important" or "game changing". 

7. **A _simple_ low-level API that supports the goal of extensibility** such that higher-level API methods can be implemented on top without disturbing the core library (which should be small).

8. **Adoption of modern, powerful, and simple tools** to develop and test the library, such as Webpack, Babel, npm, and (perhaps) Jasmine, 

9. **Use of modern web API and ECMAScript standards.**

10. **Automation of cross-browser testing** using TravisCI or Codeship + SauceLabs or BrowserStack. This was initially attempted in Fine Uploader, but became a headache to maintain due to legacy browser support and the complexity of our build system and unit tests.

11. **Centralized location for state, and a focus on stateless modules.** This will promote reusability, make debugging easier, and allow more focused unit tests to be written.