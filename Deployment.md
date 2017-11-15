## Overview

Use the following steps to deploy a new configuration of the TNC Network Site.

### Ensure the repo's in sync with `develop`

To ensure your local version of the repository's in sync with the latest `develop`, run:

```sh
git checkout develop
git pull
```

### Update `config.json`

To update the project's map, region, stats, and partners configuration, update the [config.json](https://github.com/CoastalResilienceNetwork/tnc-network-site/blob/develop/src/config.json) file.

The [wiki's "Configuration" page](https://github.com/CoastalResilienceNetwork/tnc-network-site/wiki/Configuration) documents the site's configuration options.

### Add or update images in `src/assets/images`

To add or update images for new partners or location, you'll also need to add the files in the appropriate `assets/` directory.

To update location images:

- add, update, or remove location images from [src/assets/images/locations](https://github.com/CoastalResilienceNetwork/tnc-network-site/tree/develop/src/assets/images/locations)

To update partner images:

- add, update, or remove partner images from [src/assets/images/partners](https://github.com/CoastalResilienceNetwork/tnc-network-site/tree/develop/src/assets/images/partners)

### Commit changes to `assets` and `config.json` to git

To commit these changes to git, run:

```sh
git add config.json src/assets/images/locations src/assets/images/partners
```

Next you'll need to write a brief commit message to describe the change. Run the following command, replacing `<COMMIT-MESSAGE>` with your commit message:

```sh
git commit -m "<COMMIT-MESSAGE>"
```

Finally: push your commit to the remote repository by running.

```sh
git push develop
```

### Move site assets into deployment directory

Once your changes have been committed to the `develop` branch of the GitHub repository, deploy the site by:

- downloading the [repository's source code](https://github.com/CoastalResilienceNetwork/tnc-network-site)
- deploying the files in the [src/](https://github.com/CoastalResilienceNetwork/tnc-network-site/tree/develop/src) directory to the server
