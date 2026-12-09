# 給 AI 助理

- 使用者同時使用 ChatGPT 與 Claude，兩者都必須讀這份 `AGENTS.md`；不要建立或改用 `CLAUDE.md`。
- 想保存記憶（使用者的偏好、糾正，以及之後都要遵守的規則）時，直接寫進這份 `AGENTS.md` 的對應段落，不要只存在單一工具自己的記憶或 `CLAUDE.md` 裡，這樣 ChatGPT 與 Claude 都讀得到。
- 使用者用注音輸入法，有時忘記切換，訊息會變成按鍵本身的「火星文」，例如 `su3cl3`（ㄋㄧˇ ㄏㄠˇ，你好）、`ji394su3`（ㄨㄛˇ ㄞˋ ㄋㄧˇ，我愛你）、`hk4g4`（ㄘㄜˋ ㄕˋ，測試）。看到英文字母夾著 `3`、`4`、`6`、`7` 或 `,`、`.`、`/`、`;` 的怪字串時，不要當成亂碼或英文縮寫：先依下面的大千式鍵位轉回注音（`3`、`4`、`6`、`7` 與空白是聲調，也是字與字的分界），再大致轉成漢語拼音，用讀音猜意思。猜不準時，在 chat 中說出猜測並向使用者確認。

  ```text
  1ㄅ 2ㄉ 3ˇ 4ˋ 5ㄓ 6ˊ 7˙ 8ㄚ 9ㄞ 0ㄢ -ㄦ
  qㄆ wㄊ eㄍ rㄐ tㄔ yㄗ uㄧ iㄛ oㄟ pㄣ
  aㄇ sㄋ dㄎ fㄑ gㄕ hㄘ jㄨ kㄜ lㄠ ;ㄤ
  zㄈ xㄌ cㄏ vㄒ bㄖ nㄙ mㄩ ,ㄝ .ㄡ /ㄥ
  ```

- 課程進度與考試範圍以 `進度.txt` 為準：沒列在裡面的章節就不教、不考（例如 Section 6.4）。`jjding/` 的講義與考古題寫的範圍若與 `進度.txt` 不同，以 `進度.txt` 為準。
- `.DS_Store`（macOS Finder 在每個資料夾產生的檔案）不進 git：`.gitignore` 要有 `.DS_Store` 一行（任何層級的資料夾都適用），`git add` 時也不要加進去。發現它已經被 commit 過時，只用 `git rm --cached` 不夠，還要從整個歷史中刪除，例如 `git filter-repo --invert-paths --path-glob '*.DS_Store'`。改寫歷史之後要 force push，push 之前先在 chat 中向使用者確認。

# Notebook 格式

- 講義直接呈現整理後的知識，而不需要糾正 prompt 因為 prompt 寫太快本來就很容易錯。任何需要釐清 prompter 的用詞或觀念時，在 chat 中說明，不寫進講義。例如直接介紹螢光讀取，不加上「不宜直接稱為『化學放光』」之類的話。
- 中文排版請依照 [中文文案排版指北（GitHub README）](https://github.com/sparanoid/chinese-copywriting-guidelines/blob/master/README.md)。
- 中文的並列項目，要用頓號就全部用頓號（`BEC、BSC、AWGN`），要用連接詞就全部用連接詞（`BEC 或 BSC 或 AWGN`），不要混用。用逗號或分號隔開的並列項目也一樣，不要只在最後一項之前加連接詞（如 `，以及`、`；或`）。英文列舉「前面用逗號、最後一項前加 and 或 or」的文法不適用於中文，不論有沒有 Oxford comma 都不要套用：不寫 `BEC、BSC 或 AWGN`，也不寫 `BEC、BSC、或 AWGN`。
- 矩陣方向一律使用英文 `row` 與 `column`，不使用中文對應詞，以避免地域用法歧義。
- 數學符號與公式在中英文混排時也視為英文，適用相同的空格與標點規則：與中文字之間加空格，與全形標點之間不加空格。例如 `當 $p$ 很小時`、`若 $d = 4$，則能更正 1 個錯誤`、`距離（$d$）`。
- 講義中的英文散文請依照 AMS Style Guide（AMSSG）的規範書寫，不只限於引號規則。例如採用邏輯引號（logical quotation）：句尾標點（句號、逗號等）若不屬於被引用的文字本身，應放在右引號之外，如 `the term "bounded"` 而非 `"bounded."`；只有標點本身就是引文的一部分時才放在引號內。
- 建立或修改 `.ipynb` 講義時，每個 section title（包含各級 Markdown 標題 `#` 至 `######`）必須獨立放在一個 Markdown cell；內文、公式、表格、圖片、其他標題應放在其他 cells。
- 每個 cell 的內容不得有 leading empty line 或 trailing empty line；分段所需的空白行只保留在 cell 內容中間。編輯後跑 `python3 strip_blank_lines.py` 清掉（參數與 `fix_languageid.py` 相同，`--check` 只檢查）；VS Code 拆 cell 時常留下這種空行。
- Markdown cell 大概五行，這是為了 jk 翻 cell 的時候不要一次捲動太多。依講述的步驟切 cell：展示公式和引出它的句子放在同一格，之後的說明常另起一格；主張、例子與結論各自一格。行數以呈現的高度計：`python3 line_widths.py --cells` 估計每個 Markdown cell 呈現後有幾行高（展示公式每列算一行，含分數、積分、求和等的列算兩行，每個展示公式再加一行上下留白），列出超過 7 行的；這是候選清單，一句話包住展示公式而拆不開的 cell 可以超過。Code cell 不在課堂上講解，Code cell 依功能與語意切分（例如一組資料、一個函式與它的用法、一張圖、一組檢查各一格），不要把一個函式或一個迴圈拆到兩格；在尊重功能的情況下同樣接近五行：函式太長時先抽出輔助函式或改寫得更精簡，模擬與畫圖分開成兩格。
- 講義用到的照片與圖檔（板書照片、截圖等）放在以講義日期命名的資料夾（例如 `1012/`），檔名用簡短的英文名稱（小寫、以 `-` 連接），描述圖中畫了什麼，或補充、說明了什麼，例如 `0923/ball-leaves-hilltop-anytime.png`、`0930/two-paths-around-small-rectangle.png`。不要用 `image-1.png`、`IMG_1924.jpeg` 這類流水號，也不要加 `-board`、`-annotated` 這類只說明圖片形式的字尾。檔名會出現在講義原始碼、`git log`、`ls` 中，alt text 只有渲染後才看得到。改名時一併更新講義中的連結。照片保留拍攝時的完整解析度，不要另存縮小的複本。格式要能在 VS Code 與 GitHub 上直接顯示（JPEG、PNG、WebP）；iPhone 的 HEIC 先轉成同解析度的 JPEG 再放進資料夾。同一張照片在 repo 中只留一份。
- 講義插入影片連結時，在句子裡放藍色的文字連結，例如 `see Veritasium,` 換行接 `[*The Most Underrated Algorithm*](https://www.youtube.com/watch?v=nmgFG7PUHfo).`，並在下一個 cell 同時插入一張圖，例如 `![YouTube: Veritasium, The Most Underrated Algorithm, on the fast Fourier transform](1202/veritasium-fft-video.png)`。圖片本身不做成超連結：讀者會找藍色的字，不會預期點圖片能打開影片。這張圖要像網頁截圖：YouTube 搜尋結果的那一列，含縮圖、標題、觀看次數、頻道、說明（範例見 `1202/veritasium-fft-video.png`）。只有官方縮圖（`img.youtube.com/vi/<影片ID>/...jpg`）不行，少了網頁的感覺。截圖直接請使用者提供，不要拿官方縮圖代替，也不要建議使用者為了截圖安裝瀏覽器或其他工具。官方縮圖仍可用來核對影片 ID：打開確認與影片相符（`maxresdefault.jpg` 不存在時會回傳 120×90 的佔位圖，改用 `sddefault.jpg`）。連結文字用影片目前在 YouTube 上的標題。圖片依上一條的規則命名，放進講義日期資料夾。
- Markdown 內文按句子分行，讓每個句子在呈現時也另起一行；同一段落內使用行尾兩個空格加換行，不只在原始碼中換行。長句可依語意在子句之間分行，參照使用者既有排版。空行只用於真正換段，公式前後仍遵循下述 TeX 段落規則。
- 作業題目（`A1.`、`B2..` 這類編號開頭）每一題自成一段：同一個 cell 裡的兩題之間要空一行，即使每題只有一行也一樣。只用行尾兩個空格換行的話，呈現時題目會黏在一起，看不出一題在哪裡結束。
- Sage 程式碼的 cell 語言標記使用 `python`，以顯示語法配色；每個 code cell 的 `metadata.vscode.languageId` 與 notebook 的 `metadata.language_info.name` 都設為 `python`，不可設為 `sage`。執行核心仍使用 SageMath，保留 `metadata.kernelspec` 的 SageMath 設定。儲存後檢查所有 code cells，避免編輯器留下 `languageId: sage`。
  - **不要再把語法配色改成 sage。** 缺少 `metadata.vscode.languageId` 同樣算違規：VS Code 會退回 kernelspec 的 `"language": "sage"`，結果語法配色消失。因此每個 code cell（包含新增的 cell）都必須明確寫上 `"metadata": {"vscode": {"languageId": "python"}}`。
  - 不要修改 `metadata.kernelspec`（保留 `"language": "sage"`、`"name": "sagemath"`），也不要把 `language_info.name` 改成 `sage`。
  - 每次編輯 `.ipynb` 後都要跑 `python3 fix_languageid.py`（不加參數時處理資料夾內所有講義，也可以只指定檔名），它會把缺漏或為 `sage` 的 `languageId` 補成 `python`；只檢查、不修改時加 `--check`。VS Code 存檔時會拿掉 `languageId`，所以使用者在 VS Code 編輯過的講義，commit 前也要再跑一次。三門課用同一份 `fix_languageid.py`、`strip_blank_lines.py`、`display_widths.py`、`line_widths.py`，修改時三份一起改。
  - Sage 的 preparser 會把 `^` 換成次方 `**`（`^=` 也是），所以 code cell 裡不要用 `^` 表示 XOR，改寫成 `(a + b) % 2`；也不要用 Sage 專用的 `^^`，因為 cell 標記成 `python`。Correct2026 的 1130 polar encoder 曾因此全部算錯，而用一般 Python 或 numpy 測試時看不出來。
  - 新寫或修改的 code cells 要在 SageMath kernel 中跑一次，確認沒有 error，並打開畫出的圖確認圖例、座標軸標籤沒有遮住或被切掉，例如 `sage -python -m nbconvert --to notebook --execute --ExecutePreprocessor.kernel_name=SageMath-10.10 --allow-errors --output <暫存檔> <講義>`（kernel 名稱用 `jupyter kernelspec list` 查）。這只是檢查程式能不能用：使用者會自己 run all，所以輸出寫到暫存檔，不要覆蓋講義，也不必把執行結果存進講義。
- LaTeX 原始碼要加上適當空格，讓公式容易閱讀：二元運算子與關係符號（如 `+`、`-`、`=`、`\in`、`\le`）兩側留空格，逗號後留空格。例如 `s_b(t) = A\cos(2\pi f_ct + \pi b),\qquad b \in \{0, 1\}`。上下標內例外，見下一條。
- 上標與下標（`_{...}`、`^{...}`）內的原始碼不加空格：TeX 排版上下標時本來就省略運算子、關係符號、逗號周圍的間距，原始碼也比照呈現效果。例如寫 `a_{n+1}`、`(z - a)^{n+1}`、`\sum_{n=0}^\infty`、`\oint_{|z-a|=r}`、`\sum_{n\ge1}`、`\lim_{z\to a}`，不寫 `a_{n + 1}`、`\sum_{n = 0}`、`\oint_{|z - a| = r}`、`\sum_{n \ge 1}`。`\ge`、`\to` 等控制序列前面不加空格；後面只在接字母時保留一個空格，因為 TeX 需要它來結束控制序列名稱（如 `\to a`、`\ge N`）；接數字或其他符號時不加（如 `\ge1`、`\to0`、`\to\infty`）。`\text{...}` 內的文字照常空格。上下標內也不加 `\,` 等間距指令，例如寫 `q^{\max(u-d+1,0)}`。積分的微分符號前的 `\,` 不受這項規則限制，例如 `e^{-\int P\,dx}`。上下標裡並列兩組條件時，用 `\ ` 隔開比較好讀，例如 `_{1\le i\le n,\ 0\le j\le n-k-1}`。上下標以外的部分仍依上一條加空格。
- 行內公式與前後文字的間距依上述混排規則處理；`$` 與公式內容之間不加空格。
- 函數的冪次寫在引數之後，此時引數加括號：`\sin(\pi t)^3`、`\cos(\theta)^2`，不寫成 `\sin^3(\pi t)`、`\cos^2\theta`。指數是對函數值取冪，不是函數名的一部分。
- 除此之外，函數引數**只在會被誤讀時**才加括號，不要一律加。後面緊接另一個因式或上標時加：`\cos(a) I`、`\sin(\pi t)^3`、`\ln(3/2)`、`\sin(x)\cos(x)`。後面是關係符、運算子、逗號、`\frac` 之類的群組邊界或行尾時不加，因為那些本來就分隔得很清楚：`\ln2 \approx 6.93`、`\frac{\ln2}{0.005}`、`$\sin x$`、`\sin y = 0`、`\ln|y|`。
- 算子與其作用對象之間、以及帶有上下標的因式之間，在原始碼留一個空格：`T_a y`、`D y`、`D T_a y`、`P(D) y`、`A \partial_x^2 + B \partial_x \partial_y`、`e^{-ia} z`、`\frac{a^2 D^2}{2!}`。純量並列不加空格，例如 `cy`、`iy'`、`Ce^{rt}`。函數值與其後因式之間同樣留一個空格：`\cos(a) I + \sin(a) D`，不寫成 `\cos a\,I + \sin a\,D`。
- 展示公式 `$$ ... $$` 前後的空行依 TeX 的段落語意處理：空行代表換段，不是單純增加視覺留白。公式延續前文時，前文與公式之間不加空行；後文延續同一段時，公式與後文之間也不加空行。上下都有空行會讓公式獨立成段，通常不合講述脈絡，因此不要慣例性地在兩側都加空行；只在語意確實換段時留空行。
- 展示公式呈現時太長（例如一長串等號，或用 `\qquad` 並列好幾個式子），考慮改用 `$$ \begin{aligned} ... \end{aligned} $$` 分成幾列。一串等號在某個 `=` 前斷開，各列以 `&=` 對齊；並列的式子（例如 $u_1'$ 與 $u_2'$）各佔一列，同樣以 `&=` 對齊；左邊太長、使右邊放不下時，不要在右邊中間斷：讓左邊自成一列，之後每列以 `=` 開頭，寫成 `&\text{左邊} \\ &\quad = \text{右邊}_1 \\ &\quad = \text{右邊}_2`（對齊點放在每列開頭，左邊才不會把右邊推寬）；有自然的短名字時，也可以補一個短的左邊（例如 `y &= ...`、`P(m) &= ...`）。只有右邊本身就太長時，才在它的 `+`、`-` 前斷開，續行以 `&\quad +` 開頭。用 `aligned` 放在 `$$` 內，不用 `align`，三門課都這樣寫。`python3 display_widths.py` 用 pdflatex 量出每個展示公式的寬度，列出超過 25em 的（`--max` 改上限，`--all` 列出全部）；這是候選清單，要不要拆、在哪裡拆仍依語意判斷。使用者說某個展示公式太長時，先用 `display_widths.py --all` 量它的寬度；如果比目前的上限（腳本裡的 `DEFAULT_MAX_EM`）窄，就把上限降到它的寬度以下（取整數），並在 `DEFAULT_MAX_EM` 上方的註解記下這次的寬度，三份腳本一起改。
- 不要連續放兩個以上的展示公式（兩個 `$$ ... $$` 之間沒有文字）：每個 `$$` 是獨立的展示公式，各有上下留白，列距比多列公式大，也無法對齊。並列的式子合併成一個 `aligned`，以共同的關係符號（`=`、`\Longrightarrow`、`\rightleftharpoons` 等）對齊，`(n = 1)`、`\text{second order}` 這類標註放在 `&&` 之後；沒有共同對齊點時改用 `gathered`（同樣放在 `$$` 內，不用 `gather`）。後一式是由前一式推得的步驟時不合併，改在兩式之間加連接詞（如 so、and、hence）。
- 呈現後的每一行不要太長：超過約 30em（10pt 字體；行內公式依 KaTeX 放大 1.21 倍計算，純文字約 65 個英文字元或 30 個中文字）就依下一條的斷點優先順序換行，30–33em 而沒有好斷點的行（例如一串並列的名詞）可以保留。`python3 line_widths.py` 用 pdflatex 量出每一行的寬度，列出超過 30em 的（`--max` 改上限，`--all` 列出全部）；這是候選清單，要不要斷、在哪裡斷仍依語意判斷。上限是依使用者在 Complex2026 `1106.ipynb` 手動斷行的結果校準的（2026-11-05）：34em 以上的行全部斷開，27em 以下的都保留。使用者說某一行太長時，先用 `line_widths.py --all` 量它的寬度；如果比目前的上限（腳本裡的 `DEFAULT_MAX_EM`）窄，就把上限降到它的寬度以下（取整數），並在 `DEFAULT_MAX_EM` 上方的註解記下這次的寬度，三份腳本一起改。
- 同一段落內要換行時（結尾加兩個空格的 Markdown 換行），依優先順序選擇斷點：句號後幾乎都要換行（`\allowbreak[4]` 的感覺）；分號後盡量換行（`\allowbreak[3]`），除非分號後的子句太短；冒號後與分號同級，也盡量換行，除非冒號後的內容太短，例如 `Superposition fails for nonhomogeneous equations:` 之後換行接 `if $L y_1 = g$ and ...`；非列舉用途的逗號（如 `Because A, so B` 這種連接子句而非列舉項目的逗號）也是很好的斷點，因為這類句子通常很長；行內公式 `$...$` 的開頭與結尾同樣是很好的斷點。這些標點只是提示；真正的判準是句子的語法結構（把句子看成 AST）：選最接近根的連接處斷。離根近的連接詞或介系詞（如 `with`、`and`、`so that`、`exactly when`、`which`）比深層子結構裡的逗號更好，例如 `we let $...$ with $...$ and $...$,` 在 `with` 前斷（`let` 更接近根，但在 `let` 前斷沒有意義）。主詞與述語之間是好斷點；句首的片語或子句（如 `For the same reason,`、`If $(b - a)^2 = 4ac$,`、`Over a short step $dx$,`）可以單獨成一行，但整句只需要斷一次時，選讓兩邊比較平衡的斷點。同一層的斷點之間（例如列舉裡的逗號與 `and` 都是同一層的二元連接），選在最長的那一項前面斷，讓長項自成一行、短項留在一起，就像在最長的加項前斷開一個和：`For A1–A5, write $y_1$, $y_2$, $W$,` 換行接 `and the right-hand side $f$ of the standard form only.`，斷在 `and` 前不是因為 `and` 比逗號高，而是因為最後一項最長。較長的行內公式喜歡放在行首：即使它是前面動詞、介系詞或名詞的對象，也可以在公式前斷，公式後面短短的尾巴跟著公式留在同一行，例如 `The chain rule gives` 換行接 `$\frac{dy}{dt} = \frac{dx}{dt}\frac{dy}{dx} = x\frac{dy}{dx}$, so`、`K1. Write the general solution of` 換行接 `$4x^2 y'' + y = 0$ on $(-\infty, 0)$ only.`、`The auxiliary equation` 換行接 `$m^2 - 5m + 6 = (m - 2)(m - 3) = 0$ gives`。`The chain rule gives` 這一例只在原始碼換行（`gives` 後不加兩個空格），呈現時仍是同一行。不要讓很短的開頭（如 `The chain rule`、`This explains`）單獨成一行。行內公式本身太長時，同樣在它最上層的關係符號（通常是 `=`）前拆成兩段行內公式再換行，第二段以該符號開頭，例如 `Then $u_1 y_1 + u_2 y_2 + u_3 y_3$` 換行接 `$= \ln(\sec x) + 1 - \sin(x) \ln(\sec x + \tan x)$.`。句子本身是條列時（共用的開頭後面接幾個並列的子句或述語），共用的開頭單獨一行，每個並列項各佔一行，即使開頭很短也一樣，例如 `Conclude that $\sigma$` 換行接 `maps every circle on the sphere onto a circle or a line,`，再換行接 `and that it is a line exactly when the circle passes through $N$.`；名詞的短列舉仍依上面的規則，在最長的那一項前斷。
- Markdown 原始碼的每一行以 70 個字元為目標、80 為上限：使用者自己斷的行中位數約 40 個字元；但 80 以內的行若拆開會留下很短的片段，使用者會接回去，連冒號後的斷也一樣（例如 `The three cases of this section are the three cases of 4.3 in disguise.`、`Divide by $x^2$ first: the standard form has $f = 2x^2 e^x$, not $2x^4 e^x$.`）；一個短子句（例如 `which is $G(x, 0) f(0)\,dt$`）不要為了湊字數拆成兩行，使用者會把這種拆開的行接回去。超過時依上一條的斷點順序斷開。新寫或修改的段落一開始就照這個長度斷好，不要留下長行讓使用者手動斷；改完用 `len` 檢查一次。使用者自己斷過或接回的行照原樣保留，不要再改。只因為 LaTeX 原始碼很長才需要斷、呈現時並不長的行，用一般換行（行尾不加兩個空格），呈現時仍接在同一行；要在呈現時也換行的地方才加兩個空格。拿不準時寧可斷短，太短比太長好。
- 修改使用者自己寫的文字時，保留使用者的用字與說明，只做必要的最小修改，例如換掉有歧義的記號、調整語序；不要為了精簡而刪掉使用者加的解釋。例如 1202 的 G1，使用者寫了 `a function $f(x, y, z) = f(r)$ whose value only depends on $r$`，只該把重複使用的 `f` 改成 `u(x, y, z) = f(r)`、`only depends` 改成 `depends only`，不該刪成 `if $u(x, y, z) = f(r)$`。
- 對 LaTeX 空格的詳細用法有疑問時，參照既有 `.ipynb` 講義與使用者已調整的公式格式。但既有原始碼可能有使用者沒注意到的不一致，不能當作規範的依據，也不要從既有寫法反推出新慣例。新寫的內容依 AGENTS.md 的規則；發現既有寫法與規則衝突，或遇到規則沒涵蓋的情況時，在 chat 中向使用者提出（指出位置與兩種寫法），由使用者決定。
- 講義中引用本課較早的講義（內容、圖、作業）時，寫成 `Recall that in 1021 we proved ...` 這類句子，引用作業時寫成 `Recall from the 0916 homework that ...`，用講義的日期（檔名去掉 `.ipynb`，不做連結）指明是哪一份；不要只寫 from the previous lecture 或 from an earlier lecture。
- 同時存在三門課的講義 ~/Correct2026, ~/Complex2026, ~/Differ2026，請互相參考，尤其是互相參考對方的 AGENTS.md
  - 互相參考只限於格式與排版慣例。三門是不同的課，學生不一定同時修，所以每門課的講義都要自成一體：不要引用其他課的內容，也不要假設學生學過（例如 Differ2026 的 exact equation、closed form 或 winding number 作業）；需要的概念在本課講義中自行定義。本課較早的講義則可以沿用。
- 英文標題大小寫依層級統一：`# GOOD JOB`（全大寫）、`## Good Job`（Title Case）、`### Good job`（Sentence case，以下層級亦同）。Title Case 的冠詞、連接詞、介系詞通常小寫，標題開頭、結尾、冒號後開頭除外；Sentence case 保留專有名詞與縮寫的慣用大小寫。數學公式、程式碼、連結網址保持原樣。
- LaTeX 數字的千分位分隔符號使用 `{,}`，括號內不加空格，例如 `201{,}000`；一般列舉項目或參數之間的逗號仍依原規則在逗號後留空格。
- 定義 LaTeX 巨集時使用 `\def`，不使用 `\newcommand` 或 `\renewcommand`，例如 `\def\FF{\mathbb F}`。
- 新建 `.ipynb` 講義時，先加入兩個佔位的作業 section，依序為 `## Homework Due <Today+4>` 與 `## Homework Due <Today+7>`（這門課星期三上課，即 `## Homework Due Sunday` 與 `## Homework Due Wednesday`），之後再補上實際題目內容。

# Kahoot 題型

- 使用者的 Kahoot 帳號為付費版，可用題型為：Quiz（含複選，可標記多個正確答案）、True or false、Type answer（自由輸入文字）、Slider（數值範圍作答）、Pin answer（在圖片上標記位置）、Puzzle（排序）。
- 草擬 Kahoot 題目時依內容挑選合適題型，而不要預設只有傳統四選一：分類題（order／linear 或 nonlinear／homogeneous 等獨立屬性）適合用 Quiz 複選，每個屬性各自標記對錯；數值題（例如「約 6.93 小時」「約 138.63 個月」）適合用 Slider；步驟排序類適合用 Puzzle。
