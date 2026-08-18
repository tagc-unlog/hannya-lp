# hannya-lp（旧 hannya.app）

**このリポジトリはリダイレクト専用です。LP本体は `tag-work.github.io/hannya/` に移設済み。**

- 公開URL: https://tagc.works/hannya/
- このリポジトリは `CNAME`（= `hannya.app`）を持ち、旧URLへのアクセスを新URLへ送るためだけに残している
- `index.html` / `privacy.html` / `terms.html` / `404.html` はすべて meta refresh + canonical のリダイレクトページ
- 残っている `*.png` は使っていない（`icon.png` だけリダイレクト画面で使用）

## 触るときの注意

- **`CNAME` を消さない。** 消すと hannya.app が GitHub Pages から外れ、リダイレクトが止まる
- **`app-ads.txt` はストア掲載URLを tagc.works に切り替えるまで残す。**
  切り替え後は https://tagc.works/app-ads.txt が参照される
- ドメインを手放したらこのリポジトリごと不要になる

## 経緯

hannya.app を更新しないことにしたため、LPを tagc.works 配下へ移設した。
アプリ内（hannya-app の `src/app/settings.tsx` / `src/components/ShareCard.tsx`）が
まだ hannya.app を参照しているので、ドメイン失効前にアプリ側の更新が必要。
