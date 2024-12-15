# 1. 概要

- ログインユーザーの変更方法をまとめておく
- 謝尚仁さんの [**アカウント管理課題** #17](https://github.com/otTATto/TanksG/pull/17) を参考にしている

# 2. 手順

1. MySQL を開き，各ユーザーの UUID を確認する
  ```sql
  SELECT * FROM game_users;
  ```
  ![スクリーンショット (3994)](https://github.com/user-attachments/assets/05e79c0a-61e2-41ce-a02d-a4033f06217b)

2. 自分の PC の `C:\Users\{$USERNAME}\AppData\LocalLow\DefaultCompany\TanksG` の中の `user_data.json` を開く

3. UUID を変更したいものに書き換える