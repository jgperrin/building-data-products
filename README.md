# Building Data Products — companion repository

Data contracts, data product descriptors, and figure sources for the book
**Building Data Products** by Jean-Georges Perrin (O'Reilly).

The examples follow **Climate Quantum Inc.**, the fictional climate-data company used
throughout the book. Climate Quantum sells data products, so it has subscribers: the
`Customer` contract and product here describe *its* customers, and are the same artifacts
the book carries from Chapter 2 through Chapters 9 and 10.

## Standards

| Standard | Version |
|---|---|
| [Open Data Contract Standard (ODCS)](https://github.com/bitol-io/open-data-contract-standard) | v3.2.0 |
| [Open Data Product Standard (ODPS)](https://github.com/bitol-io/open-data-product-standard) | v1.1.0 |

Both are Linux Foundation projects under [Bitol](https://bitol.io).

## Layout

| Path | Contents |
|---|---|
| `chapter-02/*.odcs.yaml` | The Customer data contract (`34cae6d7…`) carried through the book |
| `chapter-02/*.odps.yaml` | The Customer data product (`3153baf0…`) that serves it |
| `chapter-02/companion-article/` | The same contract built up step by step, for the companion article |
| `chapter-02/resources/` | DDL the contract was generated from |
| `chapter-01/` … `chapter-11/` | Figure sources (PlantUML, Mermaid) |

## Validating the contracts

```bash
pip install pyyaml jsonschema
python - <<'PY'
import json, yaml, jsonschema, glob
schema = {
    "odcs": "https://raw.githubusercontent.com/bitol-io/open-data-contract-standard/main/schema/odcs-json-schema-v3.2.0.json",
    "odps": "https://raw.githubusercontent.com/bitol-io/open-data-product-standard/main/schema/odps-json-schema-v1.1.0.json",
}
# download the two schemas, then:
for f in glob.glob("**/*.yaml", recursive=True):
    kind = "odps" if ".odps." in f else "odcs"
    doc = yaml.safe_load(open(f))
    errs = list(jsonschema.Draft201909Validator(S[kind]).iter_errors(doc))
    print(("VALID " if not errs else f"{len(errs)} err "), f)
PY
```

> **Known issue:** `companion-article/customer-base.v0.1.0.odcs.yaml` deliberately declares
> properties with a name only, to show a contract at its earliest stage. It does not validate
> against ODCS v3.x, because the schema's `logicalType: map` conditional fires when
> `logicalType` is absent and then demands a `map` key. This is a schema defect, not a
> defect in the contract.

## License

See [LICENSE](LICENSE).
