# dsh-bridge-browser

> 璁?dsh锛圖eepSeek Harness锛夌洿鎺ユ搷浣?*浣犳鍦ㄧ敤鐨?Chrome 鏍囩椤?*锛氳鍙栭〉闈€佺偣鍑汇€佸～琛ㄣ€侀€変笅鎷夈€佹嫋鎷姐€佹粴鍔ㄣ€佸鑸€佺鐞嗘爣绛鹃〉锛屽悓鏃朵繚鐣欎綘鐨勭櫥褰曟€併€佷細璇濅笌 Cookie銆?
[![npm](https://img.shields.io/npm/v/@shallbay/dsh-bridge-browser.svg)](https://www.npmjs.com/package/@shallbay/dsh-bridge-browser)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

---

## 杩欐槸浠€涔?
鏈粨搴撴槸 dsh 鐨?*娴忚鍣ㄦˉ鎻掍欢**婧愮爜锛宯pm 鍖呭悕涓?[`@shallbay/dsh-bridge-browser`](https://www.npmjs.com/package/@shallbay/dsh-bridge-browser)銆?
瀹冩槸 [`@yuxianglin/dsh-bridge-browser`](https://github.com/omdsh-dev/dsh-browser)锛堜綔鑰?Yuxiang Lin锛夌殑**鍐嶆墦鍖呯増**锛氳繍琛屾椂閫昏緫鏉ヨ嚜涓婃父 `main`锛屾湰浠撳簱缁存姢"璁╁畠鑳戒粠 npm 瀹夎銆佽窇鍦?dsh Desktop 0.2.x 涓娿€佸苟琛ラ綈涓嬫媺/婊氬姩/鎷栨嫿涓夌被椤甸潰鎿嶄綔"鎵€闇€鐨勫樊寮傦紙璇﹁ [NOTICE.md](NOTICE.md)锛夈€?
娴忚鍣ㄤ晶鏄竴涓殢 npm 鍖呭垎鍙戠殑 **Chrome MV3 鎵╁睍**锛堟瀯寤轰骇鐗╋紝涓嶅湪鏈粨搴撶殑 git 璺熻釜鑼冨洿鍐咃級銆?
## 鑳藉姏

| 宸ュ叿 | 浣滅敤 |
|---|---|
| `browser_snapshot` | 缁撴瀯鍖栨枃鏈揩鐓э細鏍囬 / URL / 姝ｆ枃 / 甯︾紪鍙风殑浜や簰鍏冪礌 / 琛ㄥ崟瀛楁 |
| `browser_click` | 鎸夌紪鍙锋垨閫夋嫨鍣ㄧ偣鍑伙紱娲惧彂瀹屾暣 pointer/mousedown/mouseup 搴忓垪锛堣嚜瀹氫箟涓嬫媺銆佽彍鍗曘€侀渶瑕佹寜涓嬬殑鎺т欢鎵嶈兘鍝嶅簲锛夛紝鏀寔鍙屽嚮銆佸彸閿€佷慨楗伴敭 |
| `browser_type` | 杈撳叆鏂囨湰锛堝吋瀹?React/Vue 鍙楁帶缁勪欢锛夛紝`replace` 鍙竻绌洪噸濉?|
| `browser_select` | **鍘熺敓 `<select>` 閫夊€?*锛氭寜 `value` / 鍙鏂囨湰 / `optionIndex` 閫変腑骞舵淳鍙?`input`+`change`锛涗笉甯﹀弬鏁版椂鍒楀嚭鎵€鏈夐€夐」 |
| `browser_drag` | **鎷栨嫿**锛氭寜涓?鈫?鎻掑€肩Щ鍔?鈫?閲婃斁锛屽彲鎸囧畾鐩爣鍏冪礌鎴栬鍙ｅ潗鏍囷紙閫傜敤浜庢粦鍧椼€佺敾甯冦€佹嫋閫夈€佺洃鍚?pointer 鐨勬帓搴忓垪琛級 |
| `browser_press` | 鎸夐敭锛圗nter / Tab / Escape / 鏂瑰悜閿€︼級 |
| `browser_scroll` | 婊氬姩 up / down / top / bottom锛?*鑷姩璇嗗埆鍐呭眰鍙粴鍔ㄥ鍣?*锛堣亰澶╁尯銆佸脊绐楁鏂囥€佽〃鏍硷級锛孌OM 婊氬姩鏃犳晥鏃惰ˉ鍙?wheel 浜嬩欢瑙﹀彂鎳掑姞杞?|
| `browser_navigate` / `browser_open_tab` / `browser_back` / `browser_forward` / `browser_reload` | 瀵艰埅 |
| `browser_list_tabs` / `browser_follow_tab` / `browser_close_tab` | 鏍囩椤垫灇涓句笌缁戝畾 |
| `browser_get_text` | 璇诲彇灞€閮ㄦ枃鏈?/ 鎳掑姞杞藉唴瀹?|
| `browser_wait` | 绛夊緟椤甸潰鍔犺浇涓庢覆鏌撶ǔ瀹?|
| `browser_upload` / `browser_clipboard` | 涓婁紶鏂囦欢銆佺湡瀹炲壀璐存澘绮樿创 |
| `browser_console_eval` / `browser_console_logs` / `browser_devtools_*` | 寮€鍙戣€呭伐鍏风粍锛堝厓绱犮€佹牱寮忋€佺綉缁滆姹傦級锛岄粯璁ゆ寜闇€鎺堟潈 |

椤甸潰浠?*绾枃鏈?*鍛堢幇锛堜笉鎴浘锛夛紝妯″瀷闈犵紪鍙峰畾浣嶅厓绱狅紱瀵嗙爜涓庢敮浠樺崱瀛楁濮嬬粓鏄剧ず涓?`鈥⑩€⑩€⑩€锛屽叾鍊间笉浼氱寮€椤甸潰銆?
## 瀹夎

鍓嶆彁锛氬凡瀹夎 dsh銆傛闈㈢璇?*鍏堝惎鍔ㄨ繃涓€娆?*锛堣繖鏍?`profiles/desktop` 鎵嶄細琚垵濮嬪寲锛夈€?
```powershell
# 妗岄潰绔?dsh plugin --profile desktop add @shallbay/dsh-bridge-browser

# 鎴?web / CLI 绔?dsh plugin --profile web add @shallbay/dsh-bridge-browser
```

瑁呭畬**閲嶅惎妗岄潰绔?*锛堣彍鍗?`Restart App and Host`锛夈€?
### 鍗歌浇

```powershell
# 妗岄潰绔?dsh plugin --profile desktop remove @shallbay/dsh-bridge-browser

# 鎴?web / CLI 绔?dsh plugin --profile web remove @shallbay/dsh-bridge-browser
```

鍗歌浇鍚庡缓璁『甯︽竻鐞嗭細

- 娈嬬暀鐩綍 `~/.dsh/profiles/<profile>/node_modules/@shallbay/dsh-bridge-browser`
- 娴忚鍣ㄩ噷宸插姞杞界殑鎵╁睍锛歚chrome://extensions` 鈫?璇ユ墿灞?鈫?**绉婚櫎**
- 鍥哄畾鎵╁睍鐩綍 `%USERPROFILE%\.dsh\browser-extension`锛堝彲閫夛級

### 鍔犺浇娴忚鍣ㄦ墿灞曪紙蹇呭仛涓€娆★級

鎵╁睍闅?npm 鍖呭彂甯冨湪 `extension/` 鐩綍锛屽寘鍐呴檮甯︿竴閿剼鏈細

```powershell
$pkg = Join-Path $HOME '.dsh\profiles\desktop\node_modules\@shallbay\dsh-bridge-browser'
powershell -ExecutionPolicy Bypass -File "$pkg\scripts\setup-extension.ps1"
```

鑴氭湰浼氭妸鎵╁睍澶嶅埗鍒?`%USERPROFILE%\.dsh\browser-extension`锛堟棫鐗堣嚜鍔ㄥ浠戒负 `.bak-<鏃堕棿鎴?`锛夊苟灏濊瘯鎵撳紑 `chrome://extensions`銆?鐒跺悗锛?*寮€鍙戣€呮ā寮?鈫?鍔犺浇宸茶В鍘嬬殑鎵╁睍绋嬪簭 鈫?閫夋嫨璇ョ洰褰?*銆?
> 涓嶈鐩存帴浠?`node_modules` 閲屽姞杞斤細閭ｄ釜璺緞浼氶殢 profile 鍒囨崲 / 渚濊禆閲嶈鑰屽彉鍖栵紝Chrome 閲岀殑鎵╁睍浼氬彉鎴?宸叉崯鍧?銆?
## 绔彛鑷姩鍙戠幇

DSH Desktop 0.2.1 璧风敤 `--port 0` 鍚姩锛學eb 绔彛姣忔鍚姩閮藉彲鑳戒笉鍚屻€傛湰鐗堟湰鏀圭敤**鍙戠幇淇℃爣**锛?
- 瀹夸富鎻掍欢鍦ㄦ湰鏈哄洖鐜笂缁戝畾 `43189鈥?3198` 涓涓€涓┖闂茬鍙ｏ紝杩斿洖鐪熷疄鐨?`ws://127.0.0.1:<绔彛>/ext/bridge`锛?- 鎵╁睍鍚姩鏃舵帰娴嬭繖 10 涓俊鏍囩鍙ｏ紝鍐嶅洖钀藉埌鍘嗗彶绔彛 `19387 / 3080 / 3081 / 3090 / 14389`锛?- 鍥犳**鎵╁睍閲岀殑"妗ユ帴鍦板潃"鐣欑┖鍗冲彲**锛屼笉鍐嶉渶瑕佸浐瀹氭闈㈢绔彛銆?
> 鏃х増鏈紙1.0.x锛夐渶瑕佸湪 profile 鐨?`cordis.patch.yml` 閲屾妸 `webserver.port` 鍥哄畾鎴?19387锛涘崌绾у埌 1.1.0 鍚庤繖涓€娈靛彲浠ュ垹鎺夛紝鎻掍欢浼氳嚜琛屽彂鐜扮鍙ｃ€傛闈㈢璁剧疆 鈫?閫氱敤閲岀殑銆屾祻瑙堝櫒妗ュ湴鍧€銆嶄竴琛屼粛浼氭樉绀哄綋鍓嶅湴鍧€锛屽彲澶嶅埗缁欓渶瑕佹墜鍔ㄥ～鍐欑殑鍦烘櫙銆?
## 浠庢簮鐮佹瀯寤?
闇€瑕?**Node `^22.19` 鎴?`>=24`**锛坄tsdown` 渚濊禆鐜颁唬 Node 鍐呭缓妯″潡锛夈€?
```powershell
npm install
npm run build        # 浜х墿鍦?lib/
```

> `lib/` 涓?`extension/` 閮芥槸鏋勫缓浜х墿锛屽凡琚?`.gitignore` 鎺掗櫎銆傛墿灞曟簮鐮佸湪涓婃父浠撳簱鐨?`extensions/dsh-browser`锛屾湰鍖呬互鏋勫缓浜х墿褰㈠紡鍒嗗彂銆?
## 涓庝笂娓哥殑宸紓

1. **鍖呮爣璇?*锛氭敼涓?`@shallbay/dsh-bridge-browser` 骞跺幓鎺?`private`锛屼娇 `dsh plugin add` 鑳戒粠 registry 瑙ｆ瀽銆?2. **peerDependencies 鏀惧** 鍒?`>=0.2.0-0 <0.3.0`锛堜笂娓镐负绮剧‘鐨?`0.2.2-rc.5`锛夛紝鏁翠釜 0.2.x 绾垮彲鐢ㄣ€?3. **琛ラ綈涓夌被椤甸潰鎿嶄綔**锛堟湰浠撳簱鐙湁锛夛細`browser_select`銆乣browser_drag`锛屼互鍙?`browser_scroll` 鐨勫唴灞傚鍣?/ wheel 鍏滃簳銆?4. **鍘嗗彶绔彛鍏滃簳**锛氬湪鎵╁睍鐨勫巻鍙叉帰娴嬬鍙ｉ噷淇濈暀 `19387`锛屾棫瀹夸富浠嶅湪杩愯鏃跺彲琚彂鐜般€?5. **鎵╁睍闅忓寘鍒嗗彂**锛歚extension/` 涓?`scripts/setup-extension.ps1` 涓€璧峰彂甯冦€?
## 鐗堟湰璁板綍

| 鐗堟湰 | 璇存槑 |
|---|---|
| 1.0.0 | 棣栦釜 npm 鐗堟湰 |
| 1.0.1 | 淇瀹㈡埛绔?bundle 鐨勬彃浠?id锛堥噸澶嶆敞鍐屽鑷?web boot 澶辫触锛?|
| 1.0.2 | 鍩轰簬涓婃父 main 閫傞厤 DSH 0.2.x锛涗慨澶?wire stream 鐨?peer 鏍￠獙 |
| 1.0.3 | 鍥炲綊淇锛氬鎴风 id锛?.0.2 閲嶆柊鏋勫缓鏃惰瑕嗙洊锛?|
| 1.0.4 | 琛ラ綈 unary `invoke` 鐨?peer 鈥斺€?淇 `session.list` / `settings.describe` 鎶?`Cannot read properties of undefined` |
| 1.0.5 | 浠呭厓鏁版嵁锛氳ˉ `repository` / `homepage` / `bugs` |
| 1.0.6 | 鍚?1.0.5锛?.0.5 鍥犻娆″彂甯冭涓柇鏈敓鏁堬紝璺宠繃锛?|
| 1.1.0 | 鍚屾涓婃父 0.1.7锛堟寚閽堝簭鍒楃偣鍑汇€乽pload/clipboard/devtools銆佸彂鐜颁俊鏍囷級锛涙柊澧?`browser_select` / `browser_drag`锛涙粴鍔ㄦ敮鎸佸唴灞傚鍣ㄤ笌 wheel 鍏滃簳 |

## 宸茬煡闄愬埗

- 妗ュ彧鎺ュ彈**涓€涓?*娲诲姩鎵╁睍杩炴帴锛涙闈㈢涓?`dsh web` 涓嶈兘鍚屾椂杩愯銆?- 鐐瑰嚮銆佽緭鍏ャ€佸鑸瓑鍐欐搷浣滈粯璁ら渶瑕佸湪娴忚鍣ㄤ晶杈规爮纭锛涢〉闈㈣鍙栨寜闇€杩涜銆?- `browser_drag` 浣跨敤鍚堟垚 pointer 浜嬩欢锛氬 JS 椹卞姩鐨勬嫋鎷芥湁鏁堬紝**鍘熺敓 HTML5 drag-and-drop 涓嶅搷搴?*锛堥渶瑕佺湡瀹炴祻瑙堝櫒杈撳叆锛屽綋鍓嶆湭鎺ュ叆 CDP 榧犳爣锛夈€?- 鑷畾涔夛紙闈炲師鐢燂級涓嬫媺锛氱敤 `browser_click` 鎵撳紑鍚庡繀椤婚噸鏂?`browser_snapshot` 鎵嶈兘鎷垮埌閫夐」缂栧彿锛涢€夐」娓叉煋鍦?closed shadow DOM 涓椂璇讳笉鍒般€?- Chrome 闇€ 116+锛汧irefox 闇€ 140+ 涓斿繀椤绘墜鍔ㄥ～鍐?`~/.dsh/ext-bridge-token`锛坄moz-extension://` 鐨?UUID 姣忔瀹夎閮戒笉鍚岋紝鏃犳硶闆堕厤缃級銆?- 鍙椾繚鎶ら〉闈紙鎵╁睍鍟嗗簵銆乣chrome://` 绛夛級鍙兘璇诲彇鏍囩椤靛厓鏁版嵁锛屼笉鑳芥搷浣?DOM銆?
## 璁稿彲涓庡綊灞?
- 璁稿彲璇侊細**MIT**锛岃 [LICENSE](LICENSE)銆?- 涓婃父椤圭洰锛歔omdsh-dev/dsh-browser](https://github.com/omdsh-dev/dsh-browser)锛屼綔鑰?**Yuxiang Lin**銆?- 鏈粨搴撲负鍐嶆墦鍖咃紝杩愯鏃堕€昏緫鐗堟潈褰掍笂娓镐綔鑰呮墍鏈夛紱鏀瑰姩娓呭崟瑙?[NOTICE.md](NOTICE.md)銆?
## 鐩綍缁撴瀯

```
src/                TypeScript 婧愮爜锛堟彃浠躲€佸崗璁€佸伐鍏枫€佸彂鐜颁俊鏍囥€佽繙绋?Host 閫傞厤锛?locale/             瀹㈡埛绔?UI 鏂囨
icon.svg            鎻掍欢鍥炬爣
scripts/            setup-extension.ps1锛堝鍒舵墿灞曞苟鎵撳紑 chrome://extensions锛?cordis.patch.yml    鎻掍欢 bundle patch锛堟敞鍐?bridge-browser 琛岋級
tsconfig.json       TS 閰嶇疆
tsdown.config.ts    鎵撳寘閰嶇疆
NOTICE.md           涓婃父褰掑睘涓庢敼鍔ㄦ竻鍗?```
