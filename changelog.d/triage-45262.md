### Fixed

- On a Mac, an Xcode 27 build that a **Workspace only** agent starts no longer stops at Swift macros
  such as `@State` and `@Observable`. Before, it stopped with "swift-plugin-server produced malformed
  response". The agent can still write only in its own folders. Claude and ChatGPT agents do not have
  this fix yet, and a project with Swift packages can still stop when Xcode reads the packages.
