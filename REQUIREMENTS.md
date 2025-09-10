# bpy-collection-orchestrator — 設計v1

Blender 4.5 対応。コレクション／オブジェクトのスナップショット、ユーザーメタ、命名・配置規則、外部API提案の適用。

---

## 1. 機能セット

* **snapshot\_scene**: シーン内の全コレクション／オブジェクトを列挙し JSON 生成。
* **UUID 付与**: 不足時に `_uuid` を自動採番（ID custom props）。
* **メタ抽出**: `meta` or `meta_json`（JSON 文字列）の統一抽出。
* **適用系**: 外部 API が返す“最適化案”JSON（rename／reparent／reorder）を適用。
* **ユーザールール**: `user_def`（Textデータブロック or 外部ファイル）を参照可能。
* **UI**: 右サイドバーの専用パネル。Snapshot/Export/Import/Apply。

---

## 2. データモデル（ID Custom Properties）

共通フィールド（Collection, Object）

```yaml
_uuid: string   # 永続的。無ければ生成（v4）
_ptr: int       # as_pointer() のキャッシュ（セッション限定）
name_full: string  # 内部ユニーク名のスナップショット
meta: dict      # ユーザー編集用（軽量）
meta_json: str  # ユーザー編集用（JSON文字列）
user_def: str   # 命名・配置規則（テキスト/パス/ID参照）
```

### JSON スナップショット スキーマ（外部APIへ送出）

```json
{
  "blender_version": "4.5",
  "scene": {
    "name": "Scene",
    "collections": [
      {
        "_uuid": "...",
        "name": "Collection",
        "meta": {"category": "env"},
        "children": [ /* nested collections */ ],
        "objects": [
          {
            "_uuid": "...",
            "name": "Cube",
            "type": "MESH",
            "meta": {"role": "prop"},
            "ptr": 140735...,
            "transform": {"location": [0,0,0], "rotation_euler": [0,0,0], "scale": [1,1,1]}
          }
        ]
      }
    ]
  },
  "rules": {
    "naming": "...user_def text...",
    "placement": "...user_def text..."
  }
}
```

### 外部API からの “適用案” スキーマ（例）

```json
{
  "version": 1,
  "renames": [
    {"uuid": "...", "new_name": "ENV__Buildings"},
    {"uuid": "...", "new_name": "PROP__Crate_A"}
  ],
  "reparent": [
    {"uuid": "child-uuid", "new_parent_collection_uuid": "parent-uuid"}
  ],
  "reorder": [
    {"parent_uuid": "parent-uuid", "uuids_in_order": ["a","b","c"]}
  ],
  "meta_updates": [
    {"uuid": "...", "meta": {"category": "env", "lod": 1}}
  ]
}
```

---

## 3. アドオン構成（ファイルツリー）

```
bpy_collection_orchestrator/
  __init__.py
  addon_prefs.py
  props.py          # PropertyGroup 定義
  operators/
    snapshot.py     # JSON生成
    apply_plan.py   # 外部案の適用
    regen_uuid.py   # UUID再付与
    export_json.py  # 保存
    import_json.py  # 読込
  ui.py             # パネル
  utils/
    jsonio.py
    walk.py         # 再帰列挙
    uuid.py
    meta.py
    reorder.py
  schemas/
    snapshot.schema.json
    plan.schema.json
```

---

## 4. API プロトコル（例: gpt-5-nano）

* **POST /plan**: 入力=スナップショットJSON＋`rules.raw`
* **出力**= 上記 “適用案” スキーマ
* 推奨プロンプト断片:

  * 「Blender の name はユニーク。破壊的変更は rename/reparent/reorder の三種で返すこと。」
  * 「UUID をキーに対象を参照。」

---

## 5. バリデーション

* `schemas/*.json` で pydantic/fastjsonschema 互換の簡易スキーマ。
* `import_json` 時に検証。

---

## 6. テキストベース `user_def` 例

```markdown
# naming
collection: ENV__{category}
object(mesh): {role}__{base}_{index}

# placement
if object.role == "prop" -> parent: collection where category=="env"
order: collection by meta.lod asc, name asc
```
