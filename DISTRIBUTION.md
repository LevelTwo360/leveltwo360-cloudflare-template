# Distribution and rights

The custom LevelTwo360 Source-Available Agency License applies to Michael Paul Vega's original project materials. See [LICENSE](LICENSE) for eligibility, permitted use and uses that require written permission. Keep the agency's hosting account, private source copy, backups and permanent credentials under agency control.

## Included materials

| Material | Origin and treatment |
| --- | --- |
| Cloudflare application, editor, viewer integration and maintenance tools | Owner-attributed LevelTwo360 source. Only the build inputs, Worker import graph, migrations, installation and agency documentation are included. |
| Marzipano browser viewer | Release 0.10.2, Google Inc., Apache 2.0. Source distribution and license match the upstream npm release after line-ending normalization. Embedded bowser, gl-matrix, hammerjs and minimal-event-emitter retain their respective terms. Bowser's reporting-contact condition applies to substantial functional modifications. |
| Backup cryptography and ZIP | The pinned ESM bundle contains @noble/ciphers 2.4.0 and fflate 0.8.2. Both use MIT terms. The checked bundle digest and build provenance are in the vendor notes. |
| QR generation and passphrase words | qrcode-generator 2.0.4 matches the upstream module. The 2,048 BIP-39 English words match the MIT-licensed python-mnemonic distribution. Both retain notices. |
| Panoramas and app icons | Three original procedural room renderings and two geometric house icons. They use no photographs, third-party textures, artwork, typefaces or client material. Other media, screenshots and binary test fixtures are excluded. |
| Typography | CSS refers to fonts available on the user's device. No font files or external font services are bundled. |
| Build software | The lockfile identifies packages downloaded by npm. The deployable source excludes node_modules, executables, native libraries and container layers. The compiled Worker was checked using Wrangler's esbuild metadata. See the [build inventory](BUILD-DEPENDENCIES.md). |

Keep the original copyright, license and component notices with private deployment and backup copies. The deployed application serves a combined text at `/legal`. Third-party permissions remain available for their respective components.

## Release and hosting

Publish a reviewed, license-cleared source tree as the **default branch of the public template repository** only after owner approval. Use a repository-root link. The maintainer's `node official/deploy-link.mjs https://github.com/LevelTwo360/leveltwo360-cloudflare-template` checks that the public default branch matches the committed files of its checkout before generating a button. After publication, perform a fresh isolated deployment before distributing invitations.

A public GitHub repository permits platform viewing and forking under GitHub's terms. Existing copies can persist. The license governs use of the owner's work subject to those platform rights, third-party terms and applicable law. Written permissions and paid Linux/service agreements should identify their scope. Distribution of a future binary or container requires its own inventory, including native libraries, relinking or corresponding-source obligations as applicable. Professional legal review may help address enforcement and jurisdiction-specific limits.
