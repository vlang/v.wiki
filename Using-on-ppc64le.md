Work with `V` has been tested on Alma 9, Debian 12.10, Ubuntu 24.10 and Alpine 3.21.

For compilation itself, follow the standard procedure.

To successfully use or compile other programs that use [closures](https://docs.vlang.io/functions-2.html#closures) you will sometimes need to `add` special flags to `VFLAGS` variable depending on your Linux based family.

| Linux based  | Power CPU | add to VFLAGS |
| :-:          | :-:       | :--           |
| Redhat       | see the documentation | None |
| Debian       | 10 only   | -cflags '-mpcrel -mprefixed -mcpu=power10' |
| Alpine       | 10 only   | -cflags '-mpcrel -mprefixed -mcpu=power10' |

If you have any questions, don't hesitate to open new [issue](https://github.com/vlang/v/issues).

Credits: the author of this article is @tankf33der, see [original](https://github.com/tankf33der/vlang-hc256/wiki/Using-on-ppc64le-(draft)).
