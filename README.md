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

---

## Update: June 2026 (追記：2026年6月)

### A Flashback During a Build Wait (ビルド待ちの瞬間に起きたフラッシュバック)

While waiting for a build to finish at my day job today, a sudden flashback brought back a crucial, forgotten specification of this system from 2008.

本日、本業のビルド待ちをしていた瞬間に脳内キャッシュが復元され、2008年当時に考えていた極めて重要な「忘れていた仕様」を思い出しました。

**Multi-Codec Face Architecture (Individual Face Encoding) (マルチコーデック・フェイス・アーキテクチャ（各面個別の符号化法指定）):**
Originally, the concept was designed so that **each of the 6 faces of the cube could be assigned its own distinct codec/encryption method individually**. 
For example, Face A could use one specific algorithm, while Face B uses a completely different one (e.g., XOR, bit-flipping, or distinct cryptographic cyphers), determined dynamically by the master key.
This multi-layered approach drastically increases the mathematical complexity and makes brute-force decryption near impossible.

元々のコンセプトでは、**立方体の6つの面それぞれに対して、個別に異なるコーデック（暗号化/符号化方式）を指定できる**設計になっていました。
例えば、マスターキーの値を元に、面Aは特定のアルゴリズム、面Bは全く別の方式（XOR、ビット反転、あるいは別の暗号化方式など）を動的に割り当てます。
この多層防御の仕組みにより、暗号の数学的複雑さは爆発的に跳ね上がり、総当たりによる解読を完全に絶望的なものにします。
