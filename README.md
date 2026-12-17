# serpwater_sim and window app — design documents and code of the simulator of water-led serpentinite ascent

Design documents and code for the simulator built in the book ***Toward a Million Lines XXVIII — Building a Simulator of Water-Led Serpentinite Ascent: Self-Opened Hydraulic Fractures in Subduction Forearcs*** (Japanese title 『LLM で 100 万行のソフトウェア開発 XXVIII — 蛇紋岩を運ぶ水の上昇のシミュレータをつくる』). **The book is a separate item, sold separately; it is not part of this repository.**

`serpwater_sim` (Python) computes how a water-filled crack, fed by the dehydration of the subducting plate, opens its own way up through the forearc and carries serpentinite mud behind it as cargo. It contains a 0D head model, a 2D vertical section (dense LU, FFT and GMRES with a low-rank correction for the free surface, optional GPU solve), path tracking of tilted cracks, a plate model of horizontal sills, a seafloor free-surface and eruption stage, a bimaterial study, a planar 3D flow, batch jobs with checkpoints, and automatic generation of figures and animations (Japanese and English). A Windows **window app** (Flutter) sets the parameters, starts the computation, shows progress and plays the animations. **The window holds no computation of its own**: every button runs a `serpwater_sim` command and reads the result files it writes. In this project **the design documents are the source of the code**.

The results are those of a model with stated assumptions: they are **not forecasts**, and the animations are **not hazard maps**.

## Download

**The ready-to-run app, the source and the animations are not in this repository's files; they are on the [Releases](../../releases) page.** The release has eight ZIPs:

| File | Contents |
|:---|:---|
| `serpwater_sim.zip` | Design documents (`docs/`, Japanese, L1–L4, 303 files; `docs_en/`, the English set: L1–L3 translated, L4 the Japanese originals), the code (`src/`, 233 `.py` files; `app/`), case files (`cases/`), and empty databases (`ledger/`) |
| `serpwater_sim_exe.zip` | The Windows window app, ready built (**Japanese screens**), with the simulator it runs and a small-example launcher |
| `serpwater_sim_exe_en.zip` | The same app with **English screens** |
| `serpwater_sim_animations.zip` | Animations of six calculated cases (a crack rising from an 18 km source to 1 km below the seafloor): 48 MP4 files with HTML viewers, in Japanese and English |
| `serpwater_animations_ja.zip`, `serpwater_animations_en.zip` | The same animations by language (Japanese, English), with viewers |
| `serpwater_animations_mp4_ja.zip`, `serpwater_animations_mp4_en.zip` | The MP4 files only (24 each) |

The app needs Python 3.11 and numpy, numba, scipy, matplotlib and pillow on your PC (`pip install .` inside the ZIPs); MP4 output needs ffmpeg. Extract to a short path. There is **no APK** (the app is a Windows desktop app). The app is **not code-signed**, so Windows may warn you. Calculation results and tests are not included.

You are free to change the design documents and the code and compare the results.

---

## License

- **The author holds the copyright.**
- **The code is under the GNU General Public License v3.0 or later (GPL-3.0-or-later).** The full text is [`LICENSE`](LICENSE). **If you modify it and distribute it, you must publish the source under the same GPL-3.0-or-later terms.**
- **The design documents and the text are under the Creative Commons Attribution-ShareAlike 4.0 International license (CC BY-SA 4.0).** This covers `docs/`, `docs_en/`, the READMEs and the other written text of this repository. **The book is not included and is not under this license** (it is sold; the author holds the copyright). See [`LICENSE-DOCS.md`](LICENSE-DOCS.md).
- **If you use them, say so.** State where it came from (the name of this repository) and keep the copyright notice. If you changed it, say that you changed it.
- **In this project the design documents are the source of the code.** When you publish something made from this code, **publish the design documents together with the code.**
- Third-party components (numpy, numba, scipy, matplotlib, pillow; the Flutter engine inside the EXEs) remain under their own original licenses.
- Provided "as is", without warranty — as the GPL-3.0 text says.

## 著作権とライセンス

- **著作権は、筆者にあります。**
- **コードは、GNU General Public License v3.0 以降（GPL-3.0-or-later）です。**全文は [`LICENSE`](LICENSE) です。**改変して配布するときは、同じ GPL-3.0 以降の条件で、ソースを公開する義務があります。**
- **設計書と文章は、Creative Commons 表示-継承 4.0 国際（CC BY-SA 4.0）です。**このリポジトリの `docs/`・`docs_en/`・README ほかの文章が当たります。**本はこのリポジトリに含まれず、このライセンスの対象でもありません**（販売物で、著作権は筆者にあります）。内容は [`LICENSE-DOCS.md`](LICENSE-DOCS.md) です。
- **使ったときは、使ったことを書いてください。**どこから使ったか（このリポジトリの名前）と、著作権の表示を、使った先に書いてください。直したときは、直したことも書いてください。
- **このプロジェクトでは、設計書がコードの源です。**コードを使って作ったものを公開するときは、**設計書も、コードと一緒に公開してください。**
- 第三者の部品（numpy・numba・scipy・matplotlib・pillow、EXE の中の Flutter の engine）は、それぞれの元のライセンスのままです。
- 現状のまま（as is）提供します。保証はありません（GPL-3.0 の全文のとおりです）。
