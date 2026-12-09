# Certbotbot

A wrapper around [certbot](https://github.com/certbot/certbot) for fetching certificates for Hubs Community Edition instances.

## Setup

Certbotbot is built as a Docker image and deployed to a Hubs Community Edition instance for use.

### Building Docker images

Docker images are automatically built and pushed to the Hubs Foundation's container registry for the base Hubs Foundation repository via the certbotbot.yml GitHub workflow.

Docker images can also be built and pushed to a container registry by the [Custom Docker Build Push workflow](https://docs.hubsfoundation.org/github-workflows) or via Docker directly on your local computer.

### Deploying Docker images

Modify `community-edition/ssl_script/cbb.yam` in your copy of the Community Edition deployment scripts to use your custom Docker image.

See the [Beginner's Guide to CE](https://docs.hubsfoundation.org/beginners-guide-to-CE) if you need to know how to set up Community Edition and get the deployment scripts.

## Usage

Certbotbot is used through the gen-ssl Community Edition script.  For more information on how to use it, see [Regenerating SSL Certificates](https://docs.hubsfoundation.org/regenerating-ssl-certificates)

## License

[MPL-2.0](./LICENSE.md)
