# Stage116 – QSP-116 Spec: Chunked Frames & MAC Integrity

このステージでは、Stage115 で実装した Async QSP プロトコルを拡張するための
仕様書（QSP-116: Chunked Frames & MAC Integrity）を策定する。

- フレームのチャンク分割／結合ルール
- フレーム単位の HMAC-SHA256 による改ざん検知
- エラーモデル（MAC検証失敗 / チャンク欠落 など）
- 次ステージ（Stage117）で実装する内容の整理

詳しくは `SPEC_116.md` を参照。
