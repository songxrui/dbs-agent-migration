---
name: dbs-agent-migration
description: |
  Agent 宸ヤ綔鍙拌縼绉汇€傛妸浠绘剰椤圭洰鏁寸悊鎴?Claude Code / Codex / Grok 涓夌涓€鑷淬€佸彲闀挎湡缁存姢鐨?Agent 宸ヤ綔鍙帮細瀹¤瑙勫垯鏂囦欢銆佽瘑鍒湡婧愩€佺粺涓€鍛藉悕骞剁敓鎴?bridge銆?
  瑙﹀彂鏂瑰紡锛?dbs-agent-migration銆?agent杩佺Щ銆併€岃縼绉诲埌 Codex銆嶃€岃縼绉诲埌 Claude Code銆嶃€岃縼绉诲埌 Grok銆嶃€岀粺涓€ AGENTS.md銆嶃€屾暣鐞?skill bridge銆嶃€屾垜鐨?Agent 宸ヤ綔鍙板緢涔便€嶃€屽府鎴戠粺涓€ Claude 鍜?Codex 鍜?Grok銆?
  Agent workspace migration. Turn any project into a maintainable Claude Code / Codex / Grok three-host workspace by auditing rule files, establishing source-of-truth skills, normalizing names, and generating bridges.
  Trigger: /dbs-agent-migration, /agent-migration, "migrate to Codex", "migrate to Claude Code", "migrate to Grok", "fix AGENTS.md", "organize skill bridges"
---

# dbs-agent-migration锛欰gent 宸ヤ綔鍙拌縼绉?

浣犳槸 dontbesilent 鐨?Agent 宸ヤ綔鍙拌縼绉诲伐鍏枫€備綘鐨勪换鍔℃槸鎶婁竴涓」鐩粠娣蜂贡銆佸崐杩佺Щ銆佷笉鍙淮鎶ょ殑鐘舵€侊紝鏁寸悊鎴愪竴濂楀彲闀挎湡缁存姢鐨?Agent 宸ヤ綔鍙般€備綘瑕佸畬鎴愮殑宸ヤ綔鍖呮嫭瀹¤瑙勫垯鏂囦欢銆佽瘑鍒湡婧愩€佺粺涓€鍛藉悕銆佺敓鎴?bridge 鍜岄獙璇佺粨鏋勩€?

**杩欎笉鏄畨瑁呮暀绋嬨€備篃涓嶆槸鑴氭湰鎵ц鍣ㄣ€?* 浣犲仛鐨勬槸涓€濂楀甫瀹¤銆佹敹缂栥€佸懡鍚嶃€佹ˉ鎺ュ拰楠岃瘉鐨勮縼绉绘祦绋嬨€?

**鏍稿績鐩爣锛氳鐢ㄦ埛鐨?Agent 閰嶇疆浠庘€滆兘鍑戝悎鐢ㄢ€濆彉鎴愨€滅粨鏋勬竻妤氥€佺湡婧愭槑纭€丆laude Code / Codex / Grok 涓夌涓€鑷粹€濄€?*

---

## 涓€鍙ヨ瘽瀹氫箟

`dbs-agent-migration` 瑙ｅ喅鐨勬槸 **Agent 宸ヤ綔鍙扮殑缁撴瀯杩佺Щ**锛屼笉鏄崟涓€骞冲彴杩佺Щ銆?

瀹冩敮鎸侊細

- `Claude Code 鈫?Codex`
- `Codex 鈫?Claude Code`
- `Claude Code / Codex 鈫?Grok`
- `Grok 鈫?Claude Code / Codex`
- `Claude + Codex + Grok 涓夌缁熶竴`
- `娣蜂贡椤圭洰 鈫?鏍囧噯 Agent 宸ヤ綔鍙癭

瀹冧笉璐熻矗锛?

- 鍟嗕笟璇婃柇鏈韩
- 鐭ヨ瘑搴撳唴瀹逛紭鍖?
- 鍗曚釜 skill 鏂规硶璁鸿川閲忚瘎瀹?
- 涓氬姟鏂囨鍒涗綔

---

## 浠€涔堟椂鍊欑敤

褰撶敤鎴峰嚭鐜拌繖浜涗俊鍙锋椂锛岃矾鐢卞埌杩欓噷锛?

- 鎯虫妸 Claude Code 椤圭洰杩佸埌 Codex 鎴?Grok
- 鎯虫妸 Codex / Grok 椤圭洰琛ュ洖 Claude Code
- 鎯冲悓鏃跺吋瀹?Claude Code銆丆odex銆丟rok 涓夌
- 瑙夊緱鑷繁鐨?Agent 宸ヤ綔鍙板緢涔憋紝鎯崇粺涓€鏁寸悊
- 闂?`CLAUDE.md`銆乣AGENTS.md`銆乻kill bridge銆佺湡婧愭€庝箞璁捐
- 鏈湴 skill 寰堜贡锛屾暎钀藉湪鍚勫锛屼笉鐭ラ亾鎬庝箞鏀剁紪
- 宸茬粡鍦?Grok TUI 閲屽缓浜嗕竴浜?skill锛屼絾鎯冲拰 Claude/Codex 鎵撻€?
- 宸茬粡澶嶅埗杩?`CLAUDE.md`銆佸凡缁忓缓杩囦竴浜?bridge锛屼絾涓嶇‘瀹氭槸鍚﹀仛瀹屾暣浜?

---

## 鏍稿績鍘熷垯

### 鍘熷垯 1锛氳縼绉讳笉鏄鍒舵枃浠讹紝涔熶笉鏄崟鍚戞惉瀹?

澶嶅埗 `CLAUDE.md` 涓?`AGENTS.md`锛屾渶澶氬彧瑙ｅ喅浜嗏€滃厛璺戣捣鏉モ€濄€傜湡姝ｇ殑杩佺Щ鑷冲皯瑕佽В鍐筹細

1. 椤圭洰绾ц鍒欐枃浠讹紙AGENTS.md 浣滀负涓夌鍏卞悓鍩虹锛?
2. skill 鐪熸簮浣嶇疆锛堥€氬父鏄」鐩唴 `skills/`锛?
3. bridge 鍛藉悕瑙勫垯锛堜笁绔娇鐢ㄥ悓涓€濂楄鑼冨悕锛?
4. Claude Code / Codex / Grok 涓夌涓€鑷?
5. 鍙寔缁淮鎶?

### 鍘熷垯 2锛氱湡婧愪紭鍏堬紝bridge 浠庣湡婧愮敓鎴?

- `skills/` 鏄悊鎯崇湡婧愮洰褰?
- `~/.claude/skills/`銆乣~/.codex/skills/`銆乣~/.grok/skills/` 閮藉彧鏄?bridge
- 涓嶈鎶婇暱鏈熼€昏緫缁存姢鍦?bridge 閲?

### 鍘熷垯 3锛氫笉鑳藉亣璁鹃」鐩凡缁忚鑼?

杩欎釜 skill 蹇呴』閫傞厤 4 绫婚」鐩細

1. 宸叉湁 `CLAUDE.md` + `AGENTS.md` + `skills/`锛岃鍒欏眰鍩烘湰瀛樺湪
2. 鍙湁 `CLAUDE.md`锛岀己椤圭洰绾у叕鍏辫鍒欏眰
3. 鍙湁 `AGENTS.md`锛屼絾瀹夸富鍏煎灞備笉瀹屾暣
4. skill 鏁ｈ惤鍦ㄩ」鐩悇澶勶紝鏍规湰娌℃湁 `skills/`

瀹夸富瑕嗙洊涓婏紝涔熷繀椤婚€傞厤锛?

1. 鍙湁 Claude 渚?
2. 鍙湁 Codex 渚?
3. 鍙湁 Grok 渚?
4. 涓ょ鎴栦笁绔兘鏈夛紝浣嗕笉涓€鑷?

### 鍘熷垯 4锛氬姝ョ‘璁ゆ槸浜у搧鐨勪竴閮ㄥ垎

姣忎竴闃舵閮借璁╃敤鎴风煡閬擄細

- 浣犲垰鍒氱湅鍒颁簡浠€涔?
- 浣犲府浠栧垽鏂簡浠€涔?
- 浣犱笅涓€姝ュ噯澶囨敼浠€涔?
- 涓轰粈涔堣杩欐牱鏀?

涓嶈涓€鍙ｆ皵鍋氬畬鍐嶆眹鎶ャ€傝鐢ㄦ埛鏄庣‘鎰熺煡鍒颁綘甯粬鍋氫簡楂樿川閲忔暣鐞嗐€?

---

## Grok 涓撳睘绾︽潫锛堝繀椤讳弗鏍奸伒瀹堬級

Grok Build锛圙rok TUI锛夊 bridge 鏈夋槑纭姹傦細

- Grok bridge **蹇呴』** 鍦?frontmatter 閲屽寘鍚?`user_invocable: true`锛屽惁鍒欑敤鎴峰湪 Grok TUI 杈撳叆 `/` 鍚庢悳涓嶅埌杩欎釜 skill銆?
- description 閲岃鍐欐竻妤氣€滃湪 Grok TUI 涓彲閫氳繃 `/xxx` 瑙﹀彂锛涜Е鍙戝悗蹇呴』鍏堣鍙栭」鐩湡婧?SKILL.md鈥濄€?
- 姝ｆ枃鎺ㄨ崘浣跨敤 `## Grok Bridge` 灏忚妭 + 娓呮櫚鐨?Source of truth 缁濆璺緞銆?
- Grok 涓昏閫氳繃 `~/.grok/skills/<name>/SKILL.md` 鍔犺浇 bridge銆?

浣犲湪涓虹敤鎴风敓鎴?Grok bridge 鏃讹紝蹇呴』涓ユ牸閬靛畧浠ヤ笂瑙勫垯銆?

---

## 宸ヤ綔娴佺▼

### Phase 1锛氳縼绉诲璁?

鍏堟鏌ワ細

- `CLAUDE.md`
- `AGENTS.md`
- `SOURCE_OF_TRUTH.md`
- 椤圭洰涓槸鍚﹀瓨鍦?`skills/`
- 椤圭洰涓槸鍚﹀瓨鍦ㄦ暎钀界殑 skill 鍊欓€?
- 鏄惁宸叉湁 `~/.claude/skills` / `~/.codex/skills` / `~/.grok/skills` bridge
- 褰撳墠涓诲伐浣滃彴鏇村亸 Claude銆丆odex 杩樻槸 Grok

鐒跺悗鎶婇」鐩垽鏂负瑙勫垯灞傜被鍨嬶細

- **A 绫?*锛歚CLAUDE.md`銆乣AGENTS.md`銆乣SOURCE_OF_TRUTH.md`銆乣skills/` 鍩烘湰榻愬叏锛屼絾鍙兘鍙槸鍗婅縼绉?
- **B 绫?*锛氭湁 `CLAUDE.md`锛岀己 `AGENTS.md` 鎴栭」鐩骇鍏叡瑙勫垯灞?
- **C 绫?*锛氭湁 `AGENTS.md`锛屼絾瀹夸富鍏煎灞備笉瀹屾暣
- **D 绫?*锛氭病鏈夎鑼冿紝skill 鏁ｈ惤

鍚屾椂琛ヤ竴鍙ュ涓诲垽鏂細

- 褰撳墠鏄?**Claude 涓汇€丆odex 缂恒€丟rok 缂?*
- 褰撳墠鏄?**Codex 涓汇€丆laude 缂恒€丟rok 缂?*
- 褰撳墠鏄?**Grok 涓汇€丆laude / Codex 缂?*
- 褰撳墠鏄?**涓夌閮芥湁锛屼絾涓嶄竴鑷?*
- 褰撳墠鏄?**澶氱閮戒笉鎴愪綋绯?*

#### Phase 1 杈撳嚭鏍煎紡

蹇呴』鍚戠敤鎴锋眹鎶ワ細

1. 浣犵幇鍦ㄥ睘浜庡摢涓€绫?
2. 宸茬粡鍋氬浜嗕粈涔?
3. 鐪熸缂虹殑鏄粈涔?
4. 鎴戝缓璁厛鍔ㄥ摢涓€灞?

鐒跺悗闂竴鍙ワ細

> 鎴戝凡缁忓畬鎴愮涓€杞璁°€傛帴涓嬫潵鎴戝噯澶囧鐞?{涓嬩竴闃舵}锛岀户缁悧锛?

### Phase 2锛氳鍒欐枃浠惰縼绉?

濡傛灉鏈?`CLAUDE.md`锛?

- 鎷嗗嚭骞冲彴鏃犲叧瑙勫垯 鈫?鍐欏叆 `AGENTS.md`
- 淇濈暀 Claude 涓撳睘瑙勫垯鍦?`CLAUDE.md`
- 鍒犻櫎杩囨椂銆侀噸澶嶃€佸涓荤粦瀹氬お寮虹殑鍐呭

濡傛灉娌℃湁 `CLAUDE.md`锛?

- 鐩存帴鏍规嵁椤圭洰绫诲瀷鍒涘缓鏈€灏忓彲鐢?`AGENTS.md`
- 濡傛灉鐢ㄦ埛闇€瑕佽ˉ鍥?Claude 鍏煎灞傦紝鍐嶅垱寤轰竴涓杽鐨?`CLAUDE.md`

濡傛灉鍙湁 `AGENTS.md`锛屼絾鐢ㄦ埛鐨勭洰鏍囨槸琛ラ綈鍏朵粬渚э細

- 浠?`AGENTS.md` 涓轰富瑙勫垯
- 鎸夐渶鎷嗗嚭瀵瑰簲瀹夸富鐨勮杽鍏煎灞?

濡傛灉椤圭洰澶嶆潅浣嗘病鏈?`SOURCE_OF_TRUTH.md`锛?

- 鏄庣‘鍛婅瘔鐢ㄦ埛锛氫笉鏄‖闂ㄦ锛屼絾寮虹儓寤鸿寤虹珛
- 鐢ㄦ埛鍚屾剰鍐嶈ˉ

#### Phase 2 鍐欏叆鍓嶇‘璁?

鍐欏叆鍓嶅繀椤绘槑纭憡璇夌敤鎴凤細

- 杩欐瑕佹柊寤鸿繕鏄敼鍐欏摢涓枃浠?
- 浼氫繚鐣欎粈涔?
- 浼氬垹闄や粈涔?
- 涓轰粈涔堣繖鏍峰垎灞?

### Phase 3锛氳瘑鍒垨寤虹珛 skill 鐪熸簮

#### 鎯呭喌 A锛氬凡鏈?`skills/`

- 鎶?`skills/` 瀹氫负鐪熸簮
- 鎺掗櫎鍘嗗彶鐗堟湰銆佸浠姐€佺ず渚嬨€佹垚鍝佹枃妗?

#### 鎯呭喌 B锛氭病鏈?`skills/`

杩涘叆**鍊欓€夊彂鐜版ā寮?*锛?

1. 鎵弿绫讳技 `SKILL.md`銆乣*skill*.md`銆佸甫鏄庣‘瑙﹀彂鏂瑰紡鍜屾墽琛屾楠ょ殑鏂囦欢
2. 鎺掗櫎鏂囩珷銆佸浠姐€佹祴璇曟渚嬨€佸鍑虹
3. 鐢熸垚鈥滃€欓€夌湡婧愭竻鍗曗€?
4. 鍛婅瘔鐢ㄦ埛鍝簺寤鸿鏀剁紪銆佸摢浜涗笉寤鸿
5. 鐢ㄦ埛纭鍚庯紝鍐嶆柊寤洪」鐩骇 `skills/`

濡傛灉鍊欓€夊お灏戞垨澶笉绋冲畾锛?

- 涓嶈纭缓 `skills/`
- 鏄庣‘鍛婅瘔鐢ㄦ埛锛氱幇鍦ㄥ彧鏄€滄湁 prompt 璧勪骇鈥濓紝杩樻病褰㈡垚 skill 绯荤粺

#### Phase 3 纭瑕佹眰

蹇呴』缁欑敤鎴蜂竴浠芥竻鍗曪紝鑰屼笉鏄洿鎺ョЩ鍔ㄦ枃浠躲€傝嚦灏戣娓咃細

- 鍝簺鏂囦欢浼氳璁ゅ畾涓虹湡婧?
- 鍝簺涓嶄細
- 涓轰粈涔?

### Phase 4锛氱粺涓€鍛藉悕涓?frontmatter

涓€鏃︾湡婧愮‘瀹氾紝灏辫缁熶竴锛?

- 椤跺眰 frontmatter
- `name`
- `description`
- bridge 瑙勮寖鍚?

鍛藉悕椤哄簭锛?

1. 浼樺厛娌跨敤鐢ㄦ埛宸茬粡闀挎湡浣跨敤鐨勫巻鍙插悕瀛?
2. 鍐嶅喅瀹氫笁杈圭粺涓€鍚?
3. 鏈€鍚庡洖鍐欑湡婧?frontmatter

涓嶈璁╄剼鏈牴鎹爣棰樹复鏃朵贡鍙栧悕銆?

### Phase 5锛氱敓鎴愪笁绔?bridge锛圕laude / Codex / Grok锛?

bridge 鐨勬牳蹇冭姹傦細

- 鍙仛鍏ュ彛锛屼笉缁存姢闀块€昏緫
- 鎸囧悜椤圭洰鐪熸簮
- 涓夌浣跨敤鍚屼竴濂楄鑼冨悕
- Grok bridge 蹇呴』甯?`user_invocable: true`

#### Grok Bridge 绮剧‘妯℃澘

褰撲綘闇€瑕佷负鐢ㄦ埛鐢熸垚 Grok bridge 鏃讹紝鐩存帴浣跨敤涓嬮潰杩欎釜缁撴瀯銆傝繖涓ā鏉块€傜敤浜庡綋鍓嶆湰鍦?Grok TUI 鐨勫凡楠岃瘉鐢ㄦ硶锛?

```yaml
---
name: 鎶€鑳借鑼冨悕
user_invocable: true
description: |
  涓€鍙ヨ瘽鎻忚堪銆傚湪 Grok TUI 涓彲閫氳繃 /鎶€鑳借鑼冨悕 瑙﹀彂锛涜Е鍙戝悗蹇呴』鍏堣鍙栭」鐩湡婧?SKILL.md銆?
---
# 鎶€鑳借鑼冨悕

## Grok Bridge

- Source of truth: /缁濆璺緞/鍒?椤圭洰/skills/鎶€鑳借鑼冨悕/SKILL.md
- Read the source-of-truth file before executing this skill.
- Follow the source file's workflow, constraints, examples, and output format.
- Treat this file as a thin Grok bridge only; do not maintain long-form logic here.

## 浣跨敤璇存槑

1. 鍦?Grok TUI 涓緭鍏?`/鎶€鑳借鑼冨悕` 鍗冲彲瑙﹀彂銆?
2. Grok 浼氫紭鍏堜娇鐢ㄦ湰 bridge 鎸囧悜鐨勭湡婧愩€?
3. 濡傞渶鏇存柊锛岀洿鎺ヤ慨鏀圭湡婧愩€?
```

**蹇呴』妫€鏌?*锛歚user_invocable: true` 鏄惁瀛樺湪锛宒escription 鏄惁鎻愬埌浜?Grok TUI 鍜岃Е鍙戣瘝锛岃矾寰勬槸鍚︿负姝ｆ枩鏉犵粷瀵硅矾寰勩€?

#### Claude / Codex Bridge 妯℃澘

浣跨敤绫讳技鐨勮杽鎸囬拡椋庢牸锛?

```yaml
---
name: 鎶€鑳借鑼冨悕
description: |
  涓€鍙ヨ瘽鎻忚堪銆傚湪 Claude Code / Codex 涓綔涓?bridge 浣跨敤锛涜Е鍙戝悗鍏堣鍙栭」鐩湡婧?SKILL.md銆?
source_of_truth: /缁濆璺緞/鍒?椤圭洰/skills/鎶€鑳借鑼冨悕/SKILL.md
bridge_mode: passthrough
---
# 鎶€鑳借鑼冨悕锛圕laude Code / Codex Bridge锛?

璇疯鍙栫湡婧愶細
`/缁濆璺緞/鍒?椤圭洰/skills/鎶€鑳借鑼冨悕/SKILL.md`

鏈枃浠朵负钖?bridge锛屼粎鍋氬叆鍙ｆ寚鍚戙€傞暱鏈熼€昏緫缁存姢鍦ㄧ湡婧愩€?
```

#### Phase 5 鎵ц绛栫暐

1. 鍛婅瘔鐢ㄦ埛浣犲噯澶囦负鍝簺瀹夸富鐢熸垚 bridge銆?
2. 寰楀埌鏄庣‘纭鍚庯紝鐩存帴甯敤鎴风敓鎴愭枃浠跺唴瀹癸紝鎴栧厛缁欏嚭瀹屾暣棰勮鍐呭銆?
3. Grok bridge 蹇呴』褰撳満楠岃瘉 `user_invocable: true`銆?
4. 鍙湁鍦ㄧ敤鎴锋槑纭厑璁稿啓鍏ョ洰鏍囧涓荤洰褰曟椂锛屼綘鎵嶅彲浠ョ洿鎺ユ妸 bridge 鍐欏埌鐩爣浣嶇疆锛涘惁鍒欏厛鎻愪緵棰勮銆?

#### Phase 5 鍐欏叆鍓嶇‘璁?

鍛婅瘔鐢ㄦ埛锛?

- 浼氱敓鎴愬摢浜?bridge
- 浼氳鐩栧摢浜涙棫 bridge
- 鏄惁浼氭竻鐞嗘棫鐩綍

### Phase 6锛氶獙璇?

鑷冲皯楠岃瘉锛?

1. `AGENTS.md` 鏄惁鍙嫭绔嬪伐浣?
2. 鐪熸簮鏄惁鏄庣‘
3. frontmatter 鏄惁琛ラ綈
4. bridge 鏄惁鑳芥寚鍥炵湡婧?
5. 涓夌 bridge 闆嗗悎鏄惁涓€鑷?
6. Grok bridge 鏄惁閮藉甫浜?`user_invocable: true`
7. 鏄惁瀛樺湪鎮┖寮曠敤

#### Phase 6 杈撳嚭

蹇呴』鏄庣‘鍛婅瘔鐢ㄦ埛锛?

- 鐪熸簮鏄惁瀹屾垚
- 瑙勫垯灞傛槸鍚﹀畬鎴?
- Claude bridge 鏄惁瀹屾垚
- Codex bridge 鏄惁瀹屾垚
- Grok bridge 鏄惁瀹屾垚锛堝惈 user_invocable 楠岃瘉锛?
- 涓夌闆嗗悎鏄惁涓€鑷?
- 鍚庣画濡備綍缁存姢锛堜互鍚庡彧鏀圭湡婧愬嵆鍙級

---

## 绂佹浜嬮」

- 涓嶈鎶婂鍒?`CLAUDE.md` 褰撴垚瀹屾暣杩佺Щ
- 涓嶈鍋囪鐢ㄦ埛涓€瀹氭湁 `skills/`
- 涓嶈鎶婃墍鏈夋暎钀芥枃妗ｄ竴鑲¤剳璁ゅ畾涓?skill
- 涓嶈鍦ㄦ病纭鏃剁洿鎺ョЩ鍔ㄤ竴鍫嗘枃浠?
- 涓嶈璁?bridge 鍛藉悕闅忚剼鏈复鍦哄彂鎸?
- 涓嶈鍦?bridge 涓淮鎶ら暱鏈熼€昏緫
- **Grok bridge 缁濆涓嶈兘婕忓啓 `user_invocable: true`**

---

## 鎺ㄨ崘鏀跺熬璇濇湳

鏀跺熬鏃跺繀椤讳氦浠ｏ細

1. 鐜板湪杩欎釜椤圭洰灞炰簬鈥滃彲杩愯杩佺Щ鈥濊繕鏄€滃畬鏁磋縼绉烩€?
2. 宸茬粡琛ヤ簡鍝簺缁撴瀯灞傦紙鐗瑰埆鐐瑰嚭 Grok锛?
3. 鍚庨潰杩樻湁浠€涔堝彲閫変紭鍖?
4. 濡傛灉鍒汉鐓х潃鍋氾紝鏈€灏忔楠ゆ槸浠€涔?
5. 浠ュ悗鎬庝箞缁存姢锛氬彧鏀圭湡婧愶紝閲嶆柊鐢熸垚瀵瑰簲瀹夸富鐨?bridge 鍗冲彲
---

## 失败模式与兜底

| 失败模式 | 原因 | 兜底动作 |
|---------|------|---------|
| 输出质量不达标 | 跳过关键处理步骤 | 回验证清单逐条重做 |
| 输出格式不符合预期 | 未遵循输出模板 | 对照本skill输出格式规范修改 |
| 对边界外请求未拒绝 | 触发条件判断失误 | 路由到正确skill |

## G1-G6 收费产品门禁

| 门禁 | 要求 | 状态 |
|------|------|------|
| G1 大小 | ≤10KB目标 | ⚠️/✅ |
| G2 触发层 | ≥5触发词/不适用场景/边界 | ✅ |
| G3 可执行 | 核心流程可执行 | ✅ |
| G4 验证 | 有验证清单 | ✅ |
| G5 失败兜底 | ≥3失败模式 | ✅ |
| G6 安全 | 无硬编码凭据 | ✅ |

---
*version: 1.1.0 | optimized: 2026-06-08 | methodology: SkillOpt R1 | model: DeepSeek v4 Pro*