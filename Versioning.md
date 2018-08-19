> :warning: **This is the documentation for older version. Please see the new documentation [Versioning](https://github.com/mogemimi/pomdog/blob/master/docs/Versioning.md) instead.**

# How does Pomdog versioning work?

Pomdog follows [semver](http://semver.org/).

1. Edit source code

```shell
vim include/Pomdog/Basic/Version.hpp
git add include/Pomdog/Basic/Version.hpp
git commit -m "Bump version to 0.1.3"
```

2. Tagging

```shell
git tag v0.1.3
git push origin v0.1.3
```