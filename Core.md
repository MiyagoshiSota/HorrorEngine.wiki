<img width="843" height="580" alt="スクリーンショット 2025-10-21 010550" src="https://github.com/user-attachments/assets/3eb96306-68dd-4239-a125-afc0bec997c3" />

<img width="1000" height="450" alt="スクリーンショット 2025-10-21 010418" src="https://github.com/user-attachments/assets/58bdfe7c-ab60-45b8-8059-5965d7ec71a2" />

## 🧩 基本構造

```
Game
 ┗ Day
     ┣ BeforeWork
     ┣ InWork
     ┗ AfterWork
         ┗ Works[]
              ┗ WorkFlow[]
                   ┗ Tasks[]
                        ┗ (Target × Action → Reward)
```

---

### 🗓️ Day

- **UnityでいうScene相当の単位。**
- 各Dayごとに登場オブジェクト・演出・異変度を管理。
- 「1Day = 1ストーリーブロック」として構成できる。

| フェーズ | 内容 |
|-----------|-------|
| **Before** | 出勤前のパート（家や通勤路など） |
| **InWork** | 仕事中のパート（職場での業務） |
| **After** | 仕事後のパート（帰宅・余韻） |

---

### 🧱 GameObject

各Dayには、その日に存在するGameObject群が含まれる。

| 分類 | 内容例 |
|------|--------|
| **Character** | NPC・客・同僚など |
| **Environment** | 建物・照明・ドア・監視カメラなど |
| **Item** | 拾えるもの・持てるもの |
| **その他** | 異変トリガー、サウンド、カメラ等 |

---

## ⚙️ 構造レイヤー詳細

### 🪞 Task

Playerが行う最小単位の操作。  
「何に」対して「何を行い」「何を得るか」で定義。

```
Target × Action = Reward
```

例：
| Target | Action | Reward |
|---------|---------|--------|
| ゴミ | 持つ | ゴミを拾う |
| NPC | 話しかける | 会話イベント |
| スイッチ | 押す | 照明が点く（あるいは点かない） |

---

### 🔄 Work Flow

Taskの集合。  
実行順序や終了条件によって2種類存在する。

| 種類 | 内容 | 終了条件 |
|------|------|-----------|
| **順序実行** | TaskA → TaskB → TaskC | 最終Task完了時 |
| **任意実行** | TaskA, TaskB, TaskC（順不同） | 特定条件達成時（例：2つ完了など） |

---

### 🧰 Work

WorkFlowの集合。  
順序または任意順で複数のWorkFlowを処理していく。

```
Work
 ┣ WorkFlow(順序実行)
 ┣ WorkFlow(任意実行)
 ┗ WorkFlow(順序実行)
```

終了条件：最後のWorkFlow完了時。

---

## 🌙 Day構成図

```
Day
 ┣ BeforeWork
 ┃   ┗ Work → Work → ...
 ┣ InWork
 ┃   ┗ Work → Work → ...
 ┗ AfterWork
     ┗ Work → Work → ...
```

Day内での進行：
```
BeforeWork → InWork → AfterWork → NextDay
```

---

## 🧠 システム思想

- **Workは“日常の行為”を再現するための構造体。**
- **異変はWorkやTaskのReward崩壊として挿入される。**
- **Day単位で管理することで、開発と演出テンポを統一。**

---

## 🧩 開発フローの利点

1. **Day単位のシーン構築が可能**
   - Lightingや配置、イベントを独立して管理できる。  
2. **Work・Taskのテンプレート化**
   - データ駆動設計にしやすく、スクリプト変更を最小限に。
3. **異変挿入の疎結合化**
   - Task単位またはWork単位でトリガーを差し込める。
4. **体験設計と開発構造の一致**
   - Before／In／Afterがそのまま「心理的リズム」になる。

---