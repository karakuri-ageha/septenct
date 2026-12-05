## 第9章：七領域の統合構造

七領域は独立して存在するのではなく、相互に影響し合う有機的な体系である。以下にSeptenctの全体構造を示す。

```mermaid
flowchart TD
    DEF[第四領域：定義] -->|言葉の基盤を提供| PRE[第一領域：前提]
    DEF -->|概念の一貫性を保証| LOG[第二領域：論理]
    DEF -->|用語の共有を担保| REF[第三領域：反論]

    PRE -->|土台の上に構築| LOG
    LOG -->|論理の穴から侵入| REF
    REF -->|前提を揺さぶる| PRE

    LOG -->|選択点を経由| BRA[第五領域：分岐]
    BRA -->|経路を経て到達| CON[第六領域：帰結]
    LOG -->|積み重ねが収束| CON
    CON -->|有効範囲を明示| RNG[第七領域：射程]

    style DEF fill:#3a2a2a,stroke:#888,color:#fff
    style PRE fill:#2a2a3a,stroke:#888,color:#fff
    style LOG fill:#2a2a3a,stroke:#888,color:#fff
    style REF fill:#2a2a3a,stroke:#888,color:#fff
    style BRA fill:#3a2a2a,stroke:#888,color:#fff
    style CON fill:#3a2a2a,stroke:#888,color:#fff
    style RNG fill:#3a2a2a,stroke:#888,color:#fff
```

**領域間の依存関係**

| 起点 | 終点 | 関係 |
| --- | --- | --- |
| 定義 | 前提 | 前提で使用する概念の意味を定義が決定する |
| 定義 | 論理 | 論理展開中の概念の一貫性を定義が保証する |
| 定義 | 反論 | 反論で使用する用語の共有を定義が担保する |
| 前提 | 論理 | 前提の品質が論理の強度の上限を決定する |
| 論理 | 反論 | 論理の穴が反論の侵入経路になる |
| 反論 | 前提 | 有効な反論は前提そのものの再検証を迫る |
| 論理 | 分岐 | 論理の中の選択点を分岐が可視化する |
| 分岐 | 帰結 | 選択された経路が帰結の内容を決定する |
| 論理 | 帰結 | 論理の積み重ねが帰結に収束する |
| 帰結 | 射程 | 帰結の有効範囲と適用条件を射程が明示する |

---
