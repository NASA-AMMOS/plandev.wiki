This document lists the instructions for building an aerie-ui Docker image with a custom base path.

### Building

1. Clone the [aerie-ui](https://github.com/NASA-AMMOS/aerie-ui) and install dependencies. Note that Node version `>=16.9.0` is required. See the [engines](https://github.com/NASA-AMMOS/aerie-ui/blob/develop/package.json#L12) property in the aerie-ui [package.json](https://github.com/NASA-AMMOS/aerie-ui/blob/develop/package.json).

    ```sh
    git clone https://github.com/NASA-AMMOS/aerie-ui.git
    cd aerie-ui
    npm install
    ```

    When you clone aerie-ui the default branch is [develop](https://github.com/NASA-AMMOS/aerie-ui/tree/develop). If you want to build an image from a [specific release](https://github.com/NASA-AMMOS/aerie-ui/releases) you have to checkout the proper tag. For example to checkout [v0.12.3](https://github.com/NASA-AMMOS/aerie-ui/releases/tag/v0.12.3) do:

    ```sh
    git checkout tags/v0.12.3 -b v0.12.3
    ```

2. Update [svelte.config.js](https://github.com/NASA-AMMOS/aerie-ui/blob/develop/svelte.config.js) with the [base path](https://github.com/NASA-AMMOS/aerie-ui/blob/develop/svelte.config.js#L12) you want to use. Note that a leading `/` is required. So for example a valid base path is `/aerie`.

3. Build the aerie-ui.

    ```sh
    npm run build
    ```

4. Build the aerie-ui Docker image. Change the tag as necessary. For example we tag the image here with `aerie-ui`:

    ```sh
    docker build -t aerie-ui .
    ```

### Cleaning

If you ever need to re-run through these instructions make sure you **always** start from a clean environment. Remove all build artifacts in aerie-ui:

```sh
rm -rf node_modules
rm -rf .svelte-kit
rm -rf build
```

Remove the built Docker image:

```sh
docker rmi aerie-ui
```

#### References

1. [aerie-ui developer documentation](https://github.com/NASA-AMMOS/aerie-ui/blob/develop/docs/DEVELOPER.md)
1. [aerie-ui deployment documentation](https://github.com/NASA-AMMOS/aerie-ui/blob/develop/docs/DEPLOYMENT.md)