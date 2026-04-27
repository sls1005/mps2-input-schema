# 國音二式輸入方案

This input schema for Rime enables you to use the MPS II (Mandarin Phonetic Symbols II, an already outdated Chinese romanization method) to input letters.

The MPS II is different from its antecessor, the original Zhuyin, as it used Latin alphabet (similar to Pinyin).

This input schema also preserved certain combinations from Hanyu Pinyin (e.g., `c`, `q`, `zh`) if not conflicting. (These don't exist in MPS II.)

### Usage

To use this, you need to install [Rime](https://rime.im/code/).

This schema also depends on `terra_pinyin`, which Rime is usually shipped with. (You don't need to install it manually unless you installed a version without it.)

After installing it, copy the `mps_ii.schema.yaml` file from this repo into the user folder of Rime.

To enable a schema, you might need to edit `default.custom.yaml` in the user folder of Rime.

After that, sync everything.
