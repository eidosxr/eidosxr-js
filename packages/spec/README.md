# EIDOS JavaScript Bindings

A lightweight, reactive JavaScript library for embedding and controlling EIDOS visualizations in web applications. Built with Valtio for natural object mutations and AJV for comprehensive schema validation.

## Features

- 🚀 **Natural API**: Mutate EIDOS specs using standard JavaScript object assignment
- ⚡ **Reactive Updates**: Changes automatically propagate to the renderer via JSON patches
- 🔍 **Schema Validation**: Comprehensive validation using AJV with detailed error messages
- 🎯 **Framework Agnostic**: Works with React, Vue, Svelte, and vanilla JavaScript
- 📦 **Lightweight**: Small bundle size with efficient reactivity
- 🔒 **Type Safe**: Full TypeScript support

## Quick Start

### Installation

```bash
npm install @oceanum/eidos
```

### React Usage (Recommended)

```tsx
import { EidosProvider, useEidosSpec } from "@oceanum/eidos";

// Define your EIDOS specification
const initialSpec = {
  version: "0.9",
  id: "my-app",
  name: "My Visualization",
  root: {
    id: "root",
    nodeType: "world",
    children: [],
  },
  data: [],
};

function App() {
  return (
    <EidosProvider
      initialSpec={initialSpec}
      options={{
        // `renderer` defaults to the renderer of this package's EIDOS
        // version; only set it to use another renderer.
        eventListener: (event) => console.log("Event:", event),
      }}
    >
      <YourComponents />
    </EidosProvider>
  );
}

// In any child component
function YourComponent() {
  const spec = useEidosSpec();

  const addLayer = () => {
    // Mutate spec directly - changes propagate automatically to iframe
    spec.root.children.push({
      id: "new-layer",
      nodeType: "worldlayer",
      layerType: "track",
    });
  };

  return <button onClick={addLayer}>Add Layer</button>;
}
```

### Vanilla JavaScript Usage

```javascript
import { render } from "@oceanum/eidos";

// Define your EIDOS specification
const spec = {
  version: "0.9",
  id: "my-app",
  name: "My Visualization",
  root: {
    id: "root",
    nodeType: "world",
    children: [],
  },
  data: [],
};

// Render in a container element
const container = document.getElementById("eidos-container");
const result = await render(container, spec, {
  eventListener: (event) => {
    console.log("Received event:", event);
  },
});

// Mutate the spec naturally - changes propagate automatically
result.spec.name = "Updated Visualization";
result.spec.root.children.push({
  id: "layer-1",
  nodeType: "worldlayer",
  layerType: "track",
});

// Clean up when done
result.destroy();
```

## Context menu

`onContextMenu` is called for a right-click on any element of the spec: a node,
panel, world layer, control group or control. Use it to open your own menu or an
editor for that element. Giving it turns off the browser's menu in the renderer.

```js
const { iframe } = await render(container, spec, {
  onContextMenu: ({ data, pos, coordinate }) => {
    const frame = iframe.getBoundingClientRect();
    openMenu({
      elementId: data.id, // its id in the spec
      nodeType: data.nodeType, // 'world', 'worldlayer', 'plot', 'panel', ...
      left: frame.left + pos[0],
      top: frame.top + pos[1],
      coordinate, // [longitude, latitude] on a map, else null
    });
  },
});
```

It needs a renderer that reports `contextMenu` events; an older one never calls it.

## Advanced Usage

### Managing Multiple EIDOS Instances

The React Context API allows you to easily manage multiple EIDOS instances in the same application. Each `EidosProvider` creates its own isolated context with its own iframe and spec.

**Option 1: Multiple Providers (Recommended)**

```tsx
import { EidosProvider, useEidosSpec } from "@oceanum/eidos";

function App() {
  return (
    <div style={{ display: 'grid', gridTemplateColumns: '1fr 1fr' }}>
      {/* Map view */}
      <EidosProvider
        initialSpec={mapSpec}
      >
        <MapControls />
      </EidosProvider>

      {/* Chart view */}
      <EidosProvider
        initialSpec={chartSpec}
      >
        <ChartControls />
      </EidosProvider>
    </div>
  );
}

function MapControls() {
  const spec = useEidosSpec(); // Gets mapSpec from nearest provider
  // Mutations only affect this instance
  const zoomIn = () => {
    spec.root.viewState.zoom += 1;
  };
  return <button onClick={zoomIn}>Zoom In</button>;
}

function ChartControls() {
  const spec = useEidosSpec(); // Gets chartSpec from nearest provider
  // Completely isolated from MapControls
  const updateData = () => {
    spec.data[0].dataSpec = newData;
  };
  return <button onClick={updateData}>Update Data</button>;
}
```

**Option 2: Low-Level Render API**

For more control, use the `render()` function directly:

```tsx
import { render } from "@oceanum/eidos";
import { useEffect, useRef, useState } from "react";

function MultiInstance() {
  const container1 = useRef(null);
  const container2 = useRef(null);
  const [specs, setSpecs] = useState({ map: null, chart: null });

  useEffect(() => {
    const init = async () => {
      const map = await render(container1.current, mapSpec);
      const chart = await render(container2.current, chartSpec);

      setSpecs({ map: map.spec, chart: chart.spec });

      return () => {
        map.destroy();
        chart.destroy();
      };
    };

    init();
  }, []);

  const updateMap = () => {
    if (specs.map) {
      specs.map.root.viewState.zoom += 1;
    }
  };

  return (
    <div>
      <div ref={container1} style={{ width: '50%', height: '100%' }} />
      <div ref={container2} style={{ width: '50%', height: '100%' }} />
      <button onClick={updateMap}>Update Map</button>
    </div>
  );
}
```

**Key Points for Multiple Instances:**

- ✅ Each instance has its own iframe and spec proxy
- ✅ Changes to one instance don't affect others
- ✅ `useEidosSpec()` always returns the spec from the nearest `EidosProvider` ancestor
- ✅ Use unique `id` values in your specs to avoid conflicts
- ✅ Each instance can connect to the same or different renderer URLs

## Framework Integration

- [React Integration](./docs/eidos/react.md) - Hooks, components, and patterns
- [Vue.js Integration](./docs/eidos/vue.md) - Composition API and component examples
- [Svelte Integration](./docs/eidos/svelte.md) - Stores and reactive patterns
- [Vanilla JavaScript](./docs/eidos/vanilla.md) - Pure JavaScript examples

## API Reference

### React Components and Hooks

#### `<EidosProvider>`

Renders an EIDOS iframe and provides the spec proxy to all child components via React Context.

**Props:**
- `initialSpec` (required): The EIDOS specification object
- `options` (optional): Render options
  - `renderer` (string): URL of the EIDOS renderer (default: the renderer of this package's EIDOS version, e.g. `https://render.eidos.oceanum.io/v0.12/index.html`)
  - `eventListener` (function): Callback for events from the renderer
  - `onContextMenu` (function): Callback for a right-click on any element of the spec (see [Context menu](#context-menu))
  - `authToken` (string | function): Authentication token for data fetching
  - `datameshToken` (string | null | function): Datamesh credential, kept apart from `authToken` (see [Credentials](#credentials))
  - `onReady`, `onError`, `readyTimeout`, `debug`: as for [`render()`](#renderelement-spec-options)
- `containerStyle` (optional): CSS styles for the iframe container (default: `{ width: '100%', height: '100%', position: 'absolute' }`)
- `onInitialized` (optional): Callback called with the spec proxy after initialization

**Example:**
```tsx
<EidosProvider
  initialSpec={mySpec}
  options={{
    eventListener: (event) => console.log(event),
  }}
  containerStyle={{ width: '100vw', height: '100vh' }}
  onInitialized={(spec) => console.log('Ready!', spec)}
>
  <YourComponents />
</EidosProvider>
```

#### `useEidosSpec()`

Hook that returns the EIDOS spec proxy from the nearest `EidosProvider` ancestor.

**Returns:** `Proxy<EidosSpec>` - The spec proxy (read and mutate directly)

**Throws:** Error if not used within an `EidosProvider`

**Example:**
```tsx
function MyComponent() {
  const spec = useEidosSpec();

  // Read from spec
  const layerCount = spec.root.children.length;

  // Mutate spec - changes sync to iframe automatically
  const addLayer = () => {
    spec.root.children.push({
      id: 'new-layer',
      nodeType: 'worldlayer',
    });
  };

  return <button onClick={addLayer}>Add Layer ({layerCount})</button>;
}
```

### Core Functions

#### `render(element, spec, options)`

Low-level function to render EIDOS in a DOM element. Use this for vanilla JavaScript or when you need more control than `EidosProvider` offers.

**Parameters:**
- `element` (HTMLElement): Container element for the iframe
- `spec` (EidosSpec): The EIDOS specification
- `options` (RenderOptions): Configuration options
  - `renderer` (string): Renderer URL (default: the renderer of this package's EIDOS version, e.g. `https://render.eidos.oceanum.io/v0.12/index.html`). A custom URL should be versioned the same way.
  - `eventListener` (function): Event callback
  - `onContextMenu` (function): Called for a right-click on any element of the spec (see [Context menu](#context-menu))
  - `authToken` (string | null | function): Auth token. Without `datameshToken`, used for every data source; with it, only for `forwardAuth` sources (see [Credentials](#credentials))
  - `datameshToken` (string | null | function): Datamesh credential, for Datamesh (oceanql) sources only (see [Credentials](#credentials))
  - `id` (string): Optional override for spec ID
  - `onChange` (function): Called with a snapshot whenever the spec proxy changes
  - `onReady` (function): Called once the renderer is ready, just before the promise resolves
  - `onError` (function): Called with the `EidosRenderError` the promise rejects with
  - `readyTimeout` (number): Milliseconds to wait for the renderer to report ready (default `30000`; `0`, `Infinity` or more than 2^31-1 waits indefinitely). If the renderer is ready by then but the schemas are still loading, the spec is rendered unvalidated with a warning.
  - `debug` (boolean): Log every message from the renderer to the console

**Returns:** `Promise<RenderResult>`, resolved once the renderer reports ready (its first `init` or `status` message) and the spec has been validated
- `spec`: The reactive spec proxy
- `iframe`: The iframe element
- `updateAuth(token)`: Update the auth token; `null` or `''` clears it (e.g. on sign-out). With `authToken` alone that clears it for `forwardAuth` sources only (see [Credentials](#credentials))
- `updateDatameshAuth(token)`: Update the Datamesh credential; `null` or `''` clears it
- `destroy()`: Cleanup function

The iframe lets the renderer ask for the camera (the `ar` view) and WebXR (Enter VR in the
`vr` and `fp` views); the browser still asks the user. If your own page is embedded or sends a
`Permissions-Policy` header, that must allow `camera` and `xr-spatial-tracking` too.

The iframe is created straight away and the spec is validated alongside it, against
the schemas of this package's EIDOS version. If the schemas cannot be loaded (for
example, `schemas.oceanum.io` is unreachable), the spec is rendered unvalidated and
a warning is logged.

**Rejects** with an `EidosRenderError`, whose `kind` is:
- `"load"`: the iframe reported a load error (most browsers do not fire one for an
  unreachable host, which shows up as `"timeout"` instead), the renderer document is
  from another origin than the renderer URL (see below), or the container was
  removed from the page before the renderer was ready (`onError` is not called for
  this one)
- `"timeout"`: the renderer did not report ready within `readyTimeout`, which is
  also how an unreachable renderer host is reported
- `"validation"`: the spec does not satisfy the EIDOS schema (the message starts with `Invalid Eidos Spec:`)

On failure the iframe is removed and the container is freed, so `render()` can be
retried in it. (Rendering into a container that already holds an embed throws a
plain `Error` before anything is created; `onError` is not called for it.)

Renderer events that arrive before the promise resolves are held and passed to
`eventListener` in a later task, after `await render()` has returned the result.
They are dropped if it rejects or the embed is destroyed first.

#### Credentials

A renderer reads data with up to two credentials:

- `authToken` is sent with the requests of `forwardAuth` zarr and pmtiles sources
  (for example datasets stored by the EIDOS platform).
- `datameshToken` is what the renderer's Datamesh connector authenticates with, for
  Datamesh (`oceanql`) sources.

Give only `authToken` and it is used for both, as in earlier versions: right for a
host whose token Datamesh accepts. Put a `datameshToken` key in the options too and
the two are kept apart: neither service ever receives the other's token. That holds
whatever the key's value: `undefined` (e.g. `datameshToken: user?.token` before
sign-in), `null`, `''` or a function resolving to any of them means "no Datamesh
credential", never "use `authToken` for Datamesh". Leave the key out for the
single-token behaviour. A viewer with no Datamesh
credential sees a "Sign in to load live Datamesh data" notice in place of each
Datamesh source, and the renderer does not wait for those sources before reporting
the view loaded.

A function is called each time the credential is sent: on every `init` from the
renderer and on each update. Rotate a credential with `updateAuth` /
`updateDatameshAuth`; clear it on sign-out by passing `null`. With `authToken` alone,
`null` or `''` clears the token for `forwardAuth` sources only, as with earlier
renderers: the Datamesh connector keeps the last token (a host may send `''` while it
withholds a token), so that host's viewers never see the sign-in notice. Clearing the
Datamesh credential needs `datameshToken`. A token function that
throws sends nothing and changes nothing (the renderer keeps what it has, and an embed
is not switched to separate credentials); `updateAuth` and `updateDatameshAuth` then
reject with its error.

```javascript
const view = await render(element, spec, {
  authToken: supabaseSession.access_token,           // forwardAuth sources only
  datameshToken: () => getDatameshTokenOrNull(),     // Datamesh sources only
});
// later
await view.updateDatameshAuth(null);                 // signed out of Datamesh
```

Separate credentials need a renderer with this support (EIDOS 0.12.5 or later, deployed
in place at `/v0.12/`). An older renderer ignores `datameshToken` and uses `authToken`
for everything, as before.

Messages to the renderer, including the auth token, are posted to the renderer's
origin rather than to `"*"`. Only for a renderer URL without an origin of its own,
such as a `data:` URL, are they posted to `"*"`. The renderer must therefore be
served from the origin of its URL. An `http:` URL redirected to `https:` on the same
host is followed, with a warning. A redirect to any other origin fails `render()`
with a `"load"` error that names both origins. If it happens after the embed is up,
a warning is logged and the renderer's messages are ignored. Use the renderer's
final URL.

**Example:**
```javascript
try {
  const result = await render(container, spec, {
    eventListener: (e) => console.log(e),
  });
  result.spec.data.push(newData);
  // Clean up
  result.destroy();
} catch (e) {
  // An EidosRenderError: e.kind is "load", "timeout" or "validation"
  console.error(e.message);
}
```

### Additional Documentation

- [Core API](./docs/eidos/api.md) - Complete API documentation
- [Events](./docs/eidos/events.md) - Event handling and communication
- [Validation](./docs/eidos/validation.md) - Schema validation details

## EIDOS version

The package is numbered for the EIDOS version it targets: `@eidosxr/spec` 0.12.x is
EIDOS 0.12. The major.minor of the package version selects both the default
renderer, `https://render.eidos.oceanum.io/v0.12/`, and the schemas a spec is
validated against, `https://schemas.oceanum.io/eidos/v0.12/`. The schemas are
published per version; the unversioned schema path is not kept in step with them.
Both must therefore be published before the package is: `npm publish` first checks
that they are (`scripts/check-release-urls.js`).

### Regenerating the interfaces (development)

`src/schema/interfaces.ts` is generated from the EIDOS JSON schemas of that same
version:

```bash
npm run generate-types -w @eidosxr/spec
```

To generate from schemas that are not published yet, point `EIDOS_SCHEMAS_URL` at
the schema directory (an absolute path) of a checkout of the
[eidos monorepo](https://github.com/eidosxr/eidos):

```bash
EIDOS_SCHEMAS_URL=/path/to/eidos/packages/schemas/src/eidos npm run generate-types -w @eidosxr/spec
```

Either way the generator stops, leaving `interfaces.ts` as it was, if the root
schema's `$id` is not this package's version or if a schema it refers to cannot be
loaded. To move to a new EIDOS version, bump the package version first.

## Examples

Check out the [examples directory](./examples/) for complete working examples in different frameworks.

## Contributing

This library is part of the [oceanum-js](https://github.com/oceanum-io/oceanum-js) project. Please see the main repository for contribution guidelines.

## License

MIT License - see the main [oceanum-js](https://github.com/oceanum-io/oceanum-js) repository for details.
