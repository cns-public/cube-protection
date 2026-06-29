# Cube Protection (Geometric Cryptography Concept)

A geometric cryptography concept originally conceptualized in September 2008. 
This repository serves as a public archive of the idea, open for anyone to explore, implement, or evolve.

2008年9月に着想した、幾何学的な暗号化（コーデック）のアイデアです。
このリポジトリはアイデアのアーカイブであり、誰でも自由に実装・発展させて構いません。

---

## 💡 The Core Concept (コア概念)

Instead of using standard 1D text strings as keys, this system utilizes a 3D Cube and its 2D net patterns (展開図) as the codec key logic.

通常の1次元の文字列を鍵にするのではなく、3次元の「立方体」と、その「2次元展開図」の性質をコーデックキーの論理として利用します。

### 🔑 Key Components (鍵の構成要素)
1. **Net Patterns (展開図パターン):** 
   There are exactly 11 valid net patterns for a cube. The specific pattern chosen acts as a fundamental part of the key.
   立方体の展開図（全11種類）のどのパターンを採用するかを鍵の要素とします。
2. **Face Data (面のデータ):** 
   Each face of the cube holds a specific matrix of data (proportional to its area) which functions as part of the key.
   正方形の面積分にあたる、各面に配置された固有の内容（マトリクスデータ）が機能します。
3. **Dynamic Read/Write Paths (動的な読み進め方):** 
   The starting vertex (頂点) and the direction (clockwise, counter-clockwise, or following the net connections) for processing data are determined dynamically based on values embedded within the codec key.
   どの頂点からスタートするか、どの方向に読み進めるかといったルール自体も、コーデックキーのどこかの値を用いて動的に決定されます。

---

## 📄 License (ライセンス)

**Do What The Fuck You Want To Public License (WTFPL) / Open Domain**
This concept is free for anyone to use. You can implement it, modify it, use it in commercial products, or leave it as a mental exercise. No credit required, but a shout-out would be nice!

このアイデアは完全に自由（WTFPL的スタンス）です。プログラムへの実装、改造、商用利用など、何にでも自由にお使いください。
