# Repository Guidelines

## Project Structure & Module Organization
- `config.toml` defines site settings, menus, and theme configuration.
- `content/` holds site pages written in Markdown with TOML front matter (`+++`).
  - `content/_index.md` is the homepage and uses the `rawhtml` shortcode for custom HTML/CSS.
  - `content/assets/` stores PDFs and images referenced by pages.
- `layouts/shortcodes/` contains custom shortcodes such as `rawhtml.html`.
- `themes/` contains the Hugo theme (`hello-friend`).

## Build, Test, and Development Commands
- `hugo server` — runs the local development server (default at `http://localhost:1313/`).
- `hugo` — builds the static site into `public/` (generated output; not tracked here).

## Coding Style & Naming Conventions
- Content uses Markdown with TOML front matter (`+++` blocks).
- Keep filenames lowercase with underscores for multiword pages (e.g., `professional_services.md`).
- Use the `rawhtml` shortcode sparingly for custom layout and keep CSS scoped to avoid global clashes.
- Maintain 2-space indentation for inline HTML/CSS blocks inside content files.

## Testing Guidelines
- No automated test framework is configured.
- Validate changes by running `hugo server` and reviewing affected pages in the browser.

## Commit & Pull Request Guidelines
- Commit messages are short, sentence-case updates (e.g., “Updated index by adding recruiting info.”).
- Prefer one logical change per commit; mention the page or asset updated.
- Pull requests should describe the change, list affected pages, and include screenshots for visual updates.

## Security & Configuration Tips
- Avoid committing generated output (`public/`) or local editor artifacts.
- Keep large assets (PDFs/images) in `content/assets/` and reference them from content.

## Profile and Publication Preferences
- On January 2, 2027, Ningxin requested removal of the IROS 2026 paper and related announcements from the website. Keep them off the site unless requested again.
- Ningxin prefers a white CCF badge with matching colored text and border at the end of each ranked conference paper, after any resource links, in `content/publications.md` (A berry red (#BE2346), B teal, C purple). Omit badges for unlisted venues. Use the CCF seventh edition (2026).
- On December 17, 2026, Ningxin reported ICLR 2027 acceptance of “D-JEPA: A Decision-Aligned Latent World Model” and “SemanticTree: Grammar-Aware Tree Allocation for Speculative Decoding.” Ningxin confirmed corresponding authorship for both ICLR 2027 papers. Author order is recorded in `content/publications.md`. All coauthors except Qifu Wen and Xi Lin are advised students, including Xuhao Liu.
- On December 9, 2026, Ningxin requested that the INFOCOM 2027, AAAI 2027, and NeurIPS 2026 entries in `content/publications.md` include conference location and date ranges in the style of the other conference papers. For NeurIPS 2026, use the Sydney main venue rather than its satellite locations.
- On December 9, 2026, Ningxin reported that two papers were accepted by INFOCOM 2027: “LeanGuard: Trace-Driven Conformance Guardrails for Protocol Simulation” by Ningxin Su, Xindan Zhang, Baochun Li, and Bo Li, with Ningxin as first author; and “Can Edge-Cloud Collaboration Enable Embodied Intelligence?” by Chengyu Wu, Lingjie Duan, and Ningxin Su, with Ningxin as corresponding author. Their titles and author order are recorded in `content/publications.md`.
- As of December 1, 2026, Ningxin's recruitment contact on the homepage is `ningxinsu711@gmail.com`; the page also lists `ningxinsu@hkust-gz.edu.cn` as a general contact address.
- On December 1, 2026, Ningxin reported that “Anticipating Physical Consequences: Skill-Conditioned World Tokens for Robotic Manipulation,” by Shuyang Hao, Shuaijun Liu, Chenglong Zhang, Feiyang You, and Ningxin Su, was accepted by AAAI 2027. The title and author order are recorded in `content/publications.md`.
- On November 16, 2026, Ningxin requested that paper title links in `content/publications.md` use the homepage link colors (`#6C8EBF`, hover `#5A7DAF`), with no underline and regular font weight.
- Ningxin Su's publications page bolds Ningxin's name and underlines advised students' names. On September 25, 2026, Ningxin explicitly confirmed that Shuaijun Liu, Feiyang You, Chengyu Wu, Shuyang Hao, Chenglong Zhang, and Xingwei Chen are Ningxin's students.
- On September 25, 2026, Ningxin reported three accepted NeurIPS 2026 papers: “Beyond Appearance Shifts: Task-Semantic Action Calibration for VLA Models,” “Toward Efficient Reasoning of Large Language Models via Latent Concept-Pyramid Modeling,” and “Patch4Patch: Restoring Structural Connectivity in Patch-based Vision Encoders.” Titles and author order are recorded in `content/publications.md`; paper links are omitted for now as requested.
- Ningxin confirmed corresponding authorship for the NeurIPS 2026 papers “Beyond Appearance Shifts: Task-Semantic Action Calibration for VLA Models” and “Toward Efficient Reasoning of Large Language Models via Latent Concept-Pyramid Modeling”; mark Ningxin’s name with `<sup>*</sup>` in those entries. Ningxin is not a corresponding author of “Patch4Patch: Restoring Structural Connectivity in Patch-based Vision Encoders.”

## Profile and Professional Service Preferences
- On November 16, 2026, Ningxin chose descending year sections with roles grouped within each year and a separate bullet for each conference on `content/professional_services.md`. Each entry should include the conference dates and location. Use confirmed workshop dates when available; otherwise mark the workshop date as to be announced and identify the parent conference date range separately.
- On November 11, 2026, Ningxin requested that the conference service entries in `content/professional_services.md` be grouped by year and include conference locations. Use descending year headings and split entries covering multiple years into the relevant years.
- The existing professional service profile records Ningxin as General Co-Chairs of the INFOCOM EIN Workshop 2027 and Organizing Committee Member of the INFOCOM EIN Workshop 2026.
- In 2026, Ningxin is a panellist on “Agentic AI at the Wireless Edge” at IEEE MASS; a TPC member for ACM WWW, ACM MobiHoc, IEEE MASS, and IEEE ICPADS; and a Session Chair for IEEE/ACM IWQoS and IEEE MASS.
- Ningxin is a TPC member for IEEE ICPADS 2025, Web Chair for IEEE MetaCom 2024 and 2025, and an Artifacts Evaluation Committee Member for Middleware 2024. The page also lists reviewing for ICRL (as currently spelled on the page), ICML, NeurIPS, INFOCOM, ICRA, IROS, IEEE/ACM Transactions on Networking, IEEE Journal on Selected Areas in Communications, IEEE Transactions on Parallel and Distributed Systems, and IEEE Transactions on Dependable and Secure Computing.
