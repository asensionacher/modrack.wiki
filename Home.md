# ModRack documentation

Set up a private registry for your team's modules, providers, and remote state.
The current release is intended for local evaluation, not production.
The web interface supports local username/password accounts. Terraform CLI can
sign in through the web application, and CI can use static bearer tokens.
External identity providers such as Microsoft Entra ID are not implemented.

<a id="current-scope"></a>

## Get started

<a id="local-quickstart"></a>

Follow the [local quickstart](https://github.com/asensionacher/modrack/wiki/getting-started)
to configure credentials, trust the development certificate, and start ModRack.

## Work with your registry

<a id="register-a-module-and-publish-versions"></a>
<a id="use-a-module"></a>
<a id="roles-and-tokens"></a>
<a id="create-local-users"></a>
<a id="remote-state"></a>
<a id="register-and-publish-a-provider"></a>
<a id="install-providers-with-terraform"></a>
<a id="install-providers"></a>
<a id="architecture-and-extension-points"></a>

- [Modules](https://github.com/asensionacher/modrack/wiki/modules): register a Git repository,
  publish versions, and install a module.
- [Providers](https://github.com/asensionacher/modrack/wiki/providers): publish provider packages
  and configure a private registry or mirror.
- [Remote state](https://github.com/asensionacher/modrack/wiki/remote-state): configure a
  workspace and understand state storage and locking.
- [Access and users](https://github.com/asensionacher/modrack/wiki/access): manage local accounts,
  namespace roles, and tokens.
- [Architecture](https://github.com/asensionacher/modrack/wiki/architecture): explore service
  boundaries and extension points.

## Client compatibility

Integration tests cover Terraform 1.17.3 and OpenTofu 1.13.12 for module
downloads, provider installation, and local execution with remote state.
OpenTofu interactive login has not been tested; use a static token as described
in the [module guide](https://github.com/asensionacher/modrack/wiki/modules#use-a-module).

State is not encrypted by the application, and account password changes and
recovery are not yet available. Review the security notes in the guides before
using this project.
