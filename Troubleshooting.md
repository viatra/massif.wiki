**Issue**: `libstdc++.so.6` version `glibcxx_3.4.<version>` not found.

**[Solution](https://stackoverflow.com/a/46613656/8147542)**: make sure you have the version of the standard library specified in the error message by issuing `strings /usr/lib/x86_64-linux-gnu/libstdc++.so.6 | grep GLIBCXX`. If not, upgrade your version of the standard library.