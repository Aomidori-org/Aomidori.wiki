# Aomidori
Aomidori is a VERY opinionated JavaScript framework.

It is designed to give you flexibility with underlying technologies (inc. legacy stacks), but makes specific decisions on how the project is setup.

Aomidori is inspired by SvelteKit, NextJS and Remix

# Types of projects
There are two types of Aomidori projects you can have.
- Website
- Component Framework

# Why Aomidori

# File structure
```
public            -- Any public assets
src
  components      -- Any components that you which to define AND export should be placed in here
  design          -- Reusable design components should be placed here
  global          -- Any global config files 
                         WARN: ASSUME FILES WILL BE PUBLIC AND SHARED WITH ALL OTHER AOMIDORI PROJECTS
                               THAT MAY BE JOINED WITH WEAVE
  routes          -- Any files you want route-able (read routing for more details)
  css             -- Any CSS files
  utils           -- Utility (helper) functions
```

## Routing
Aomidori uses a file system based router.

Prefix any route with `:` to make it a dynamic segment

| Route Name              | Usage                                                       |
| ----------------------- | ----------------------------------------------------------- |
| layout.aomi             | Used to specify the route layout                            |
| page.aomi               | Used as the main page content                               |
| 404.aomi                | Rendered when not-found (for child routes)                  |
| error.aomi              | Rendered when an error is encountered (server+client)       |
| .{slot}.aomi            | Define custom-elements (not exported)                       |
| +server.ts              | Fetch data (SSR)                                            |
| +client.ts              | Fetch data (CSR)                                            |
| +server.{slot}.ts       | Fetch data (SSR)                                            |
| +client.{slot}.ts       | Fetch data (CSR)                                            |

#### What is `.{slot}`
prefixing an `aomi` file with a period allows you to define/render an aomidori-element and add data-fetching

These components can be rendered server-side, and rehydrated on the client.

## Importing from another Aomidori project

All Aomidori projects export a manifest-v1 file containing all of the aomi files in the components directory, which can be loaded via dynamic remote containers.

If you use Weave (or a similar technology), you can use user-overrides to safely test your changes