KaraxSP uses a specific file structure to build your Karax dream app. Here is a quick explanation.

**Note**: all KaraxSP relevant files start with a dollar sign (`$`), as they can't be compiled by the Nim compiler

## Routing

KaraxSP doesn't use filesystem-based routing as it can become an headcache very quickly to have multiple files with the same name
as your project scales. All routes should be defined in the `$router` file.

Here's the example router file that gets generated on `./karaxsp init`:

    include karax/prelude
    include components/mainComponent
    include components/notFound


    proc router(data: RouterData): VNode =
        buildHtml(tdiv):
            if data.hashPart == "#/" or data.hashPart == "":
                mainComponent()
            else:
                notFound()

    setRenderer(router)


Karax and two example components get included in the router. Routes are defined in the `router` procedure:

- If the hash part is `#` (the root hash) or it's empty, the main component is going to be rendered
- Else, since no other route has been defined, the not found component is going to be rendered

The router is then initialized as every other component with `setRenderer`

**Note**: the example router works with vanilla Karax too, as this is not KaraxSP specific magic. Under the hood, the 
router it's just the only file that's getting directly compiled.

## `/static` VS `/src`

You should use `/src` to store the components that are referenced in the router. 

You should use `/static` to store all the non-interactive files that are going to be served by the SPA.

Some examples:
| `/src`           | `/static`   |
|------------------|-------------|
| Karax Components |             |
| Nim modules      |             |
|                  | Images      |
|                  | Static HTML |
|                  | Manifest    |

### Notes about `/static`
There are a few reserved filenames inside `/static`:
- `$container.html` allows you to modify the HTML container of your SPA, to define meta tags, OpenGraph tags and other SEO relevant stuff
- `$icon.ico/png/webp/jpeg/jpg/etc.` will allow you to easily use the same icon as your favicon, your maskable PWA icons, your Apple loading icons and eventually your Android, iOS, Windows, MacOS and Linux assets (yes, I'm planning easy platform shipping)