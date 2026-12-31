<p align="center">
  <a href="https://openworldrepo.com"><img src="banner.png" alt="Open World Repo: the world's written heritage in full text, on a shelf of leather-bound books"></a>
</p>

Open World Repo brings together the written heritage of the world, from east to west and north to south: Greek, Latin and Sanskrit literature, the Chinese classics, the Tibetan canon, Syriac, Coptic and Ethiopic works, and novels and plays of Europe. Every work has a permanent ID, and every text names its source, its edition and its licence.

**[Browse the collection at openworldrepo.com](https://openworldrepo.com)**, in 20 languages.

| Repository | What it holds |
| --- | --- |
| [openworldrepo](https://github.com/openworldrepo/openworldrepo) | The catalog and the full texts: 13,348 works in 14,813 editions |
| [text-east-asia](https://github.com/openworldrepo/text-east-asia) | Most of the Chinese texts |
| [owrep](https://github.com/openworldrepo/owrep) | The Rust core, the `owr` command and the app: search, read, download, cite, and convert to txt, md, json or csv |

There is a full copy of the texts and the catalog on [Hugging Face](https://huggingface.co/openworldrepo), renewed after every release.

### Try it

Install `owr` with any one of these:

```text
pip install owrep
npm install -g owrep
cargo install owrep
```

Then open the library in a window, or find a work and save it as plain text:

```text
owr app
owr search iliad
owr export homer-iliad -f txt
```

### Take part

Found a mistake in a title, a date or a text, or know an edition we should add? Open an issue in [openworldrepo](https://github.com/openworldrepo/openworldrepo/issues).

The texts come from eleven open archives, among them the [Perseus Digital Library](https://www.perseus.tufts.edu), [Kanripo](https://www.kanripo.org), [ELTeC](https://www.distant-reading.net/eltec/) and [DraCor](https://dracor.org). Each keeps its own licence, and some may not be used commercially. The catalog is CC BY 4.0 and the code is MIT.

Works of the Islamic world are in the sister project, [Open Islamic Repo](https://github.com/openislamicrepo).
