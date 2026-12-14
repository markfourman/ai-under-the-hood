# AI Under the Hood

**Live demo:** https://markfourman.github.io/ai-under-the-hood/

A hands-on web page with eleven small stations that show how AI works:
odds vs. rules, tokens, an animated look inside the network, read/think/write, local RAM limits, cloud vs. local speed,
buy vs. subscribe, the RAM shortage, MCP / A2A / n8n, and how to build your own app.

- One file: `index.html`. No sign-in, no AI calls, no tracking. Nothing you type leaves the page.
- Works on a phone and a laptop. Has a light/dark switch.
- Every number has a "source" link that jumps to an APA-style Sources list (station 11).

## Publish it on GitHub Pages (about 5 minutes)

1. Sign in to GitHub and click **New repository**.
2. Name it `ai-under-the-hood`. Choose **Public**. Click **Create repository**.
3. Click **uploading an existing file**, drag in `index.html` (and this `README.md`), then click **Commit changes**.
4. Open the repository's **Settings**, then **Pages** (in the left sidebar).
5. Under the publishing source, choose to deploy from a branch. Pick the **main** branch and the **/ (root)** folder, then **Save**.
6. Wait up to 10 minutes. GitHub then shows **Visit site**. The address will look like
   `https://markfourman.github.io/ai-under-the-hood/`.

(Steps follow GitHub Docs, "Creating a GitHub Pages site," retrieved December 14, 2026.
The slide deck's QR code points to the address above. If you use a different repository name, make a new QR code.)

## Check before you share

- Open each source link in station 11. Save any page you rely on to the Wayback Machine
  (https://web.archive.org/save), because web pages move.
- The speed for your laptop (13 tokens/sec) is your own measurement. The Mac Studio price
  (CA$32,999) and the Claude plan prices are editable in station 7.
- Illustrations are labelled on the page: the odds in station 1, the example thinking amount in
  station 4, the wafer squares in station 8, and the made-up order in station 9.
- The 4-hour vs. 15-minute video test is cited through a secondary summary (MindStudio, n.d.).
  If you find the original video, add its title, channel and date to the Sources list in `index.html`.

## Editing

Open `index.html` in any text editor. The numbers live near the top of each station's script block
(search for `tps:` for speeds, `gb:` for model sizes, and `value="32999"` for the Mac price).

## More of my learning apps

Built the same way (plan first, then Claude, then GitHub Pages):

| App | What it teaches |
|---|---|
| [Cargo Voyage](https://markfourman.github.io/cargo-voyage/) | How import and export logistics work, by sea and air |
| [Supply Chain Workbook](https://markfourman.github.io/supply-chain-workbook) | Supply chain challenges in a business-dashboard style |
| [Incoterms Explorer](https://markfourman.github.io/incoterms-explorer/) | How cost and risk move from EXW to DDP |
| [Integrated vs. Modular Slider](https://markfourman.github.io/design-modularity-slider/) | Integrated vs. modular product design, in 3D |
| [Insure It or Risk It?](https://markfourman.github.io/cargo-insurance-explorer/) | Marine cargo insurance choices |
| [Canada's Free Trade Map](https://markfourman.github.io/canada-fta-map/) | Which countries have a free trade agreement with Canada |
| [LTL & LCL Freight Charges Explorer](https://markfourman.github.io/LTL-LCL-Freight-Charges-Explorer/) | Chargeable weight, density and the next weight break |
| [ERPsim Co-pilot](https://github.com/markfourman/ERPSIM_Copilot) (code) | An AI advisor that reads live ERPsim game data |

Made by Mark Fourmanovskis, Supply Chain Management, Seneca Polytechnic · [LinkedIn](https://www.linkedin.com/in/mark-fourmanovskis/)
