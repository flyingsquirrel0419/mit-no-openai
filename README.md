<p align="center">
  <img src="assets/banner.svg" alt="MIT + NO OPENAI: Use the tools. Keep your rights." width="860">
</p>

<h1 align="center">MITNO · MIT + NO OPENAI</h1>

<p align="center"><strong>Use Codex if you want. That doesn’t grant OpenAI rights to reuse your work.</strong></p>

<p align="center">
  <a href="LICENSE">License text</a> ·
  <a href="#how-to-use-it">How to use it</a> ·
  <a href="examples/sample-project/">Worked example</a> ·
  <a href="#faq">FAQ</a>
</p>

## Why this exists

Choosing a coding assistant and deciding who can reuse your work are two separate decisions. **MITNO** is the project name. The license itself is **MITNOAI-1.0**. It puts that distinction in writing: it offers broad permissions to most recipients while withholding a grant to OpenAI and the other parties defined in [section 2](LICENSE). It takes inspiration from [MIT + NO CLAUDE](https://github.com/the-shop/mitnc), with its own license text.

## What the license covers

| Who | What the license grants |
| :-- | :-- |
| Recipients outside the exclusion | Permission to use, modify, redistribute, sublicense, and sell the work, subject to the conditions in the license. Keep the required notices and do not knowingly supply covered material to an excluded party. |
| Independent developers using AI tools | You may use ChatGPT, Codex, the OpenAI API, or other tools to process your own request. This does not grant the provider rights to retain or reuse the work for its own purposes. |
| OpenAI and other excluded parties | No grant for rights controlled by the licensor. The exclusion covers more than model training, including copying and redistribution. |

## How to use it

1. Read the [license](LICENSE) and check that you control the rights to the files you intend to cover. If your repository already has a license, review existing grants and contributor rights before changing anything.
2. Copy the template into your project, fill in the year and rights holder, and identify which files it covers. See the [sample project](examples/sample-project/) for a completed license and a README notice.
3. If you publish a package, update its metadata to point to the correct license.

   | Ecosystem | Example |
   | :-- | :-- |
   | [npm](https://docs.npmjs.com/cli/v11/configuring-npm/package-json#license) | `"license": "SEE LICENSE IN LICENSE"` |
   | [Cargo](https://doc.rust-lang.org/cargo/reference/manifest.html#the-license-and-license-file-fields) | Set `license-file = "LICENSE"` in `[package]` rather than a `license` string. |
   | [Python](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/#license) | With a PEP 639-capable build backend, set `license = "LicenseRef-MITNOAI-1.0"` and `license-files = ["LICENSE"]` in `[project]`. |

`LicenseRef-MITNOAI-1.0` is a custom SPDX-style identifier, not an entry in the SPDX License List. Do not label a package using these terms as plain MIT.

## FAQ

**Can I use Codex on a project with this license?**

Yes, for your own work as an independent developer. The license does not override the tool’s data controls or service terms. Check those before sending code.

**Does changing the license take away permissions already granted?**

No. Earlier grants remain in place. Do not remove upstream notices or try to relicense third-party contributions without the necessary rights.

**Does this stop bots from reading my public repository?**

No. The license text is not an access control. On a site you control, [OpenAI’s crawler documentation](https://developers.openai.com/api/docs/bots) explains how to handle GPTBot separately from OAI-SearchBot in the host’s `robots.txt`. A file committed to a GitHub repository does not set GitHub’s crawler rules.

## Important notes

- This is a **source-available** license, not MIT and not approved as [OSI open source](https://opensource.org/osd).
- It has **not been legally reviewed**. A withheld grant is not a guarantee of enforceability or a finding that any particular use infringes.
- To copy or modify the license wording itself, see [Template terms](TEMPLATE-TERMS.md). Those terms are separate from the terms governing a project that adopts it.
