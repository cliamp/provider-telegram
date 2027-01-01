# Telegram for cliamp

Install this standalone WebAssembly provider with a cliamp build that supports external Wasm providers. The repository includes `telegram.wasm`.

You install plugins at your own risk. Review the source and permissions before you approve a plugin.

```sh
cliamp plugins install cliamp/provider-telegram
cliamp setup telegram
cliamp --provider telegram
```

Register your Telegram client application. Supply its `api_id` and `api_hash` and your phone in international format. Use `password` only for two-step verification. Press Enter in the provider pane to submit your code. `Ctrl+P` selects chats. The guest runs gotd and uses connections restricted to Telegram data centers. It supplies encoded audio chunks to the player. Local native caches and sign-ins do not transfer.

## Configuration

Open `cliamp setup` and select **Telegram** under **Provider Plugins**. Press `Ctrl+S` to save. Press `p` to open the provider or `d` to make it your startup source.

Use `[plugins.telegram]` in `config.toml` for ordinary settings. `cliamp setup telegram` puts secret values in the plugin credential store. Restart cliamp after setup.

| Key | Storage |
|---|---|
| `api_id` | Plugin config |
| `api_hash` | Credential store |
| `phone` | Plugin config |
| `password` | Credential store |
| `chats` | Plugin config |

The module requests these permissions: `provider`, `credentials`, `telegram`. Inspect `plugin.json` for all features.

## Build and test

Use Go 1.26.11 and the cliamp CLI. `plugin.json` declares settings and permissions. The build embeds `setup.json` with the form hints and rules. The SDK and service code are in this repository. The build does not need a cliamp checkout.

```sh
make check
cliamp plugins install ./telegram.wasm
```

The unit tests use local fixtures and no personal account. To update an installation from GitHub, run `cliamp plugins update telegram`.

## Credits

Carlos, [@cartudev](https://github.com/cartudev), built the original MTProto Telegram provider in cliamp before the move to WebAssembly. See [bjarneo/cliamp#651](https://github.com/bjarneo/cliamp/pull/651).

## License

The source derives from the cliamp provider. See [LICENSE](LICENSE).
