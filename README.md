# Ginkgo Cloud Lab

A Biorouter extension for Ginkgo Bioworks cloud lab.

Retired. This extension no longer calls any cloud lab and only reports that it is retired. Remove it.

Current version: **0.2.0**

> **Retired.** Ginkgo Cloud Lab was retired on 2026-11-22 and no longer calls any service. Why: It was a generic wrapper for a cloud lab API address the person had to supply, and it was never checked against a real service. Use instead: Use the laboratory-automation-planning skill in BAAM.

This is the final release of a retired Biorouter extension. It replaces every
earlier tool with one, `ginkgo_status`, which shows the notice above. It holds no
credentials, reads no setting and calls no service. Remove the extension in
Biorouter once you no longer need the notice.

## Tools

- `ginkgo_status`: shows why Ginkgo Cloud Lab was retired and what to use instead. It calls no service.

## Bundled skills

Every skill an earlier release bundled is kept, and each now says where its content
moved. An update never deletes a file an earlier version installed, so keeping the
paths is what replaces the old instructions.

## Develop and release

```bash
uv sync
uv run python -m unittest discover -s tests -v
uv run python scripts/build_brxt.py
```

Do not edit `src/ginkgocloudlabagent/_kit/` or `tests/kit_testing/`: they are vendored from the BRXT
adapter kit in the Biorouter repository (`scripts/brxt-adapter-kit/`).

## Provenance and credits

Made by the Baranzini Lab (Wanjun Gu, UCSF).

Original work of the Baranzini Lab.

Version 0.2.0 of `ginkgocloudlabagent` reports that this extension is retired.

The extension and the Biorouter BRXT adapter kit 1.0.0 used for this release are licensed under Apache-2.0.

### Data and services

The catalog lists Ginkgo Bioworks as the service provider for version 0.1.0. The provider’s account-specific terms were unverified when the catalog recorded them on November 27, 2026.

### Earlier versions

Version 0.1.0 drew its choice of service from Scientific Agent Skills by K-Dense Inc.

Timothy Kassis, Vinayak Agarwal, Yuhuan He, Darshil Patel and Aubrey M. Brueckner. Scientific Agent Skills: A Library of Procedural Knowledge for Research Agents. arXiv:2609.00065 (2026). doi:10.48550/arXiv.2609.00065

### Contributors

- Wanjun Gu, Baranzini Lab, UCSF: author

This extension's copyright line and licence are in `LICENSE` and `NOTICE`.

Curated and organized by Wanjun Gu, Baranzini Lab, UCSF.

## License

Apache-2.0. See `LICENSE` and `NOTICE`.
