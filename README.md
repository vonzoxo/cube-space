# Cube Space · 魔方空间

[English](#english) · [简体中文](#简体中文) · [日本語](#日本語) · [한국어](#한국어) · [GitHub Pages](#github-pages)

## English

Play 19 cube sizes, from **2×2 to 20×20**, in a single HTML file. Drag any layer, practice algorithms one move at a time, or race the clock on your phone or computer.

**Play offline** — Download [index.html](./index.html) using GitHub’s **Download raw file** button, open it in a browser, and choose a language. All graphics, sounds, and game logic are included. No installation or build step is required.

### Try a four-move sequence

Start with the 3×3 cube. Open **Algorithms**, find **Right-hand trigger**, and select **Play**. Watch the highlighted layer as the cube turns through `R U R′ U′`. Play the sequence six times in total to return to the starting position, or choose **Inverse** to undo one run.

### Controls

| Action | Desktop | Touchscreen |
| --- | --- | --- |
| Turn a layer | Drag a tile along a row or column | Swipe a tile with one finger |
| Rotate the view | Drag the background or right-drag | Swipe the background |
| Zoom | Scroll the wheel | Pinch |
| Pan while zoomed in | Shift + drag | Drag with two fingers |
| Reset the view | Double-click the background or press Home | Double-tap the background |
| Undo / redo | Ctrl + Z / Ctrl + Y or the toolbar | Tap Undo / Redo |

### Practice and timing

- **Hints** highlights the next layer and shows which way to swipe. Select **Step** to watch a single turn.
- **Algorithms** changes with cube size. Larger cubes include center and wing cycles. You can play each sequence forward or in reverse.
- **Auto solve** shows an arrow, turns one layer, and pauses briefly before the next move. Pause, resume, or choose 0.5×, 1×, 1.5×, or 2× speed. On a solved cube, it starts a short scramble-and-solve demo.
- **Shuffle** starts a fresh challenge. The timer starts with the first move. The results dialog shows the cube size, move count, and elapsed time.

Hints and Auto solve retrace the current session’s scramble and moves, combining some repeated turns. The solution may not be the shortest. Undo is limited to the last 10 moves per cube size. This limit does not shorten the solve history.

Switching sizes keeps each cube’s progress while the page is open. Reloading clears the puzzles and opens the language picker again.

## 简体中文

**魔方空间**把 2 阶到 20 阶共 19 种魔方装进了一个 HTML 文件。下载 [index.html](./index.html)，用浏览器打开，选择语言即可离线游玩。电脑和手机都能用。

第一次玩，可以先在三阶魔方里打开 **魔方公式 → 右手四步 → 演示**，观察 `R U R′ U′` 如何改变色块位置。连续做六遍就会回到原来的状态。只想退回刚才那一遍，选择 **逆演示** 即可。

| 操作 | 电脑 | 手机 |
| --- | --- | --- |
| 转动任意一层 | 沿色块所在行或列拖动 | 单指滑动色块 |
| 旋转视角 | 拖动空白处或按住右键拖动 | 单指滑动空白处 |
| 缩放 | 鼠标滚轮 | 双指捏合或张开 |
| 放大后平移 | 按住 Shift 拖动 | 双指拖动 |
| 视角复位 | 双击空白处或按 Home | 双击空白处 |
| 撤销与重做 | Ctrl + Z、Ctrl + Y 或工具栏 | 点击撤销或重做 |

- **帮助模式**会高亮下一层并用箭头指示方向。可以自己沿箭头滑动，也可以点「转一步」看演示。
- **魔方公式**随阶数变化。高阶魔方可练习中心块、翼棱三循环，偶数阶还有对棱互换。公式会直接作用于当前魔方。
- **自动模式**每次只转一层，支持暂停、继续和 0.5×、1×、1.5×、2× 四档速度。在已复原的魔方上开启时，会先打乱再演示复原。
- **计时挑战**从打乱后的第一步开始。六面复原后，弹框显示阶数、总步数和用时，点击「再来一局」即可重新打乱。

提示和自动复原会逆向执行本局的打乱与操作记录，并合并部分重复转动，不保证最短解。每个阶数最多撤销最近 10 步，自动复原仍可使用完整记录。

同一页面内切换阶数会保留各自的进度。刷新后进度清空，需要重新选择语言。

## 日本語

**キューブ空間**では、2×2から20×20までの19種類のキューブで遊べます。[index.html](./index.html) をダウンロードしてブラウザで開き、「日本語」を選んでください。オフラインでも遊べます。

- マスを縦か横にドラッグすると、その層が回ります。背景をドラッグすると視点が変わります。拡大にはマウスホイールかピンチ操作を使います。
- **ヒント**で次の層と向きを確認できます。**手順集**では、サイズに応じた手順を再生・逆再生できます。
- **自動復元**では1手ずつ動きを確認できます。途中で一時停止したり、再生速度を変更したりできます。
- 各サイズで直近10手まで戻せます。6面が揃うと、手数とタイムが表示されます。

ヒントと自動復元は、混ぜた手順と操作履歴を逆にたどります。最短手順とは限りません。ページを再読み込みすると進捗が消え、言語選択画面に戻ります。

## 한국어

**큐브 공간**에서는 2×2부터 20×20까지 19가지 크기의 큐브를 즐길 수 있습니다. [index.html](./index.html)을 다운로드해 브라우저에서 열고 한국어를 선택하세요. 오프라인에서도 플레이할 수 있습니다.

- 색이 있는 칸을 가로 또는 세로로 밀면 해당 층이 돌아갑니다. 배경을 드래그하면 시점이 바뀝니다. 마우스 휠이나 두 손가락으로 확대할 수 있습니다.
- **힌트**에서 다음에 돌릴 층과 방향을 확인하세요. **공식 모음**에서는 크기에 맞는 공식을 정방향이나 역방향으로 재생할 수 있습니다.
- **자동 완성**은 한 번에 한 층씩 돌립니다. 중간에 일시 정지하거나 재생 속도를 바꿀 수 있습니다.
- 큐브 크기별로 최근 10수까지 취소할 수 있습니다. 여섯 면을 모두 맞추면 총 회전 수와 걸린 시간이 표시됩니다.

힌트와 자동 완성은 이번 게임의 섞기와 조작 기록을 거꾸로 따라갑니다. 최단 해법은 아닐 수 있습니다. 페이지를 새로 고치면 진행 상황이 초기화되고 언어 선택 화면이 다시 열립니다.

## GitHub Pages

1. Place `index.html` and `README.md` at the root of your repository on the `main` branch.
2. Open **Settings → Pages** and choose **Deploy from a branch**.
3. Select **main** and **/ (root)**, then click **Save**.
4. Once deployment finishes, open the site URL shown in **Pages**.

Only `index.html` is needed to run the game. To publish a new version, replace that file on the publishing branch.

[GitHub Pages documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
